# Dragon Dance (2011, NESiCAxLive) – TeknoParrot fixes

**Status:** Boots and plays fullscreen under TeknoParrot (profile `DragonDanceNesica`) after:

1. Patching `game_liong.exe` (3 small code patches, below).
2. On displays without a native 640×480 mode (most 1440p/4K monitors), adding that mode back in the GPU driver.

Tested on Windows 11 with an NVIDIA RTX 3050 and a 3840×2160 display.

---

## Symptoms before the fix

- A small window titled `malloc 32:… p:…` appears in the background. This is the game's own debug window, which puts memory statistics in its title bar.
- An `Unable to initialize audio mixer` error box opens behind the NOTICE screen. The old workaround was pressing **Enter** to close it.
- About 30–40 seconds after launch the game closes with no message. Windows Event Viewer logs an access violation (`0xC0000005`) in `game_liong.exe` at offset `0x1174b`.
- Once it does boot, it runs in a tiny 640×480 window, whatever TeknoParrot's DisplayMode is set to. Clicking outside the window pauses the game.

---

## Part 1 – Patching `game_liong.exe`

The patches are against this exe:

| | Size | CRC32 | MD5 |
|---|---|---|---|
| Original | 4,005,376 | `E35694FF` | `DFD4CF584EC927D61E9C0666342CF1F4` |
| Patched | 4,005,376 | `F13B9808` | `94A34AD9C89D3CD918DEA1F5C5EF1FB8` |

All three patches change code in place. The PE header and section table are untouched. *(An earlier attempt that grew the `.text` section to make room for new code was rejected by TeknoParrot's CRC check: the game exited with code `0x539`.)*

### Patch 1 – Skip the "Unable to initialize audio mixer" popup

| File offset | Original bytes | Patched bytes |
|---|---|---|
| `0x26677F` (20 bytes) | `6A 10 68 A0 CE 6B 00 68 E8 D6 6F 00 6A 00 FF 15 08 03 69 00` | `90` × 20 |

**Why:** the game sets the Windows master volume through the legacy `winmm` mixer API. It opens the mixer, then passes the returned **handle** to `mixerGetLineInfoA` without the `MIXER_OBJECTF_HMIXER` flag. Windows reads the handle as a device ID and rejects it, so this fails on every PC, whatever audio hardware is installed. The game then shows a modal `MessageBoxA` and waits. Pressing Enter only closed that box. The patch NOPs out the `MessageBoxA` call; the function still returns "failed", exactly as if Enter had been pressed. Audio works normally. The only effect is that the game doesn't change the Windows master volume.

### Patch 2 – Disable the parent-process watchdog

| File offset | Original bytes | Patched bytes |
|---|---|---|
| `0x1510` (1 byte) | `55` | `C3` (`ret`) |

**Why:** during startup the game uses `CreateToolhelp32Snapshot` to find its parent process. On a cabinet that's the NESiCA launcher; under TeknoParrot it's `OpenParrotLoader.exe`. The game opens the parent with `OpenProcess`, and if that fails or the parent has exited, it calls `ExitProcess(0)` with no message. The patch makes the function return immediately. Nothing uses its result.

### Patch 3 – Null check on the NESiCA countdown overlay (the actual crash)

| File offset | Original bytes | Patched bytes |
|---|---|---|
| `0x10B36` (21 bytes) | `55 8B EC 81 EC D8 02 00 00 89 8D 28 FD FF FF 8B 85 28 FD FF FF` | `E3 FB 55 8B EC 81 EC D8 02 00 00 89 8D 28 FD FF FF 89 C8 90 90` |

**Why:** each frame, the game draws the NESiCA network-countdown overlay (`NxLCountDownRenderer_*.tga`) once a "ready" flag is set. A separate code path frees the overlay object and sets its pointer to `NULL`, but doesn't clear the flag. On the next frame the draw function runs with a null `this` pointer and crashes, which is the `0xC0000005` at offset `0x1174b`. The patch adds `jecxz` at the start of the draw function so it returns immediately (through an existing `ret 4`) when the object is null. The rest of the function is unchanged, except that it reads the pointer straight from `ecx` instead of reloading it. Under TeknoParrot the only effect is that the countdown overlay isn't drawn.

### Applying the patches

**Option A: patch script (recommended)**

Save `Patch-DragonDance.ps1` (below) in the game folder and run it from that folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\Patch-DragonDance.ps1
```

The script checks every original byte before writing anything, so it refuses to touch a different exe version. It saves the original as `game_liong.exe.orig` and is safe to run more than once.

<details>
<summary>Patch-DragonDance.ps1</summary>

```powershell
param([string]$Exe = ".\game_liong.exe")
$ErrorActionPreference = 'Stop'
$Exe = (Resolve-Path $Exe).Path
$bytes = [IO.File]::ReadAllBytes($Exe)
$patches = @(
  @{ Name = 'Skip "Unable to initialize audio mixer" popup'; Offset = 0x26677F
     Old = '6A 10 68 A0 CE 6B 00 68 E8 D6 6F 00 6A 00 FF 15 08 03 69 00'
     New = '90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90' },
  @{ Name = 'Disable parent-process watchdog'; Offset = 0x1510
     Old = '55'
     New = 'C3' },
  @{ Name = 'Null check on NESiCA countdown overlay draw'; Offset = 0x10B36
     Old = '55 8B EC 81 EC D8 02 00 00 89 8D 28 FD FF FF 8B 85 28 FD FF FF'
     New = 'E3 FB 55 8B EC 81 EC D8 02 00 00 89 8D 28 FD FF FF 89 C8 90 90' }
)
function ConvertTo-ByteArray([string]$hex) { [byte[]]($hex -split ' ' | ForEach-Object { [Convert]::ToByte($_, 16) }) }
foreach ($p in $patches) {
  $old = ConvertTo-ByteArray $p.Old; $new = ConvertTo-ByteArray $p.New
  $cur = $bytes[$p.Offset..($p.Offset + $old.Length - 1)]
  if (-not (Compare-Object $cur $new -SyncWindow 0)) { Write-Host "Already applied: $($p.Name)"; continue }
  if (Compare-Object $cur $old -SyncWindow 0) { throw "Unexpected bytes at 0x$('{0:X}' -f $p.Offset) - wrong game_liong.exe version? Nothing was written." }
  [Array]::Copy($new, 0, $bytes, $p.Offset, $new.Length)
  Write-Host "Patched: $($p.Name)"
}
if (-not (Test-Path "$Exe.orig")) { Copy-Item $Exe "$Exe.orig"; Write-Host "Backup saved as $Exe.orig" }
[IO.File]::WriteAllBytes($Exe, $bytes)
Write-Host "Done."
```

</details>

**Option B: hex editor**

Make a backup, then type in the patched bytes from the three tables above at the file offsets shown. Check the result against the patched CRC32/MD5.

### Files in the game folder

- `iDmacDrv32.dll` is required. TeknoParrot copies it in automatically.
- **Remove `ddraw.dll` (DDrawCompat)** if your copy of the game has one. With this game it crashes inside `ddraw.dll` itself. The game runs fine on Windows' own DirectDraw.
- No compatibility settings and no admin rights are needed for the exe or for TeknoParrot.

---

## Part 2 – Fullscreen on displays without 640×480 (NVIDIA)

The game is designed to run fullscreen at **640×480**: its default config, `Mahjong/Data/Loader/Native/Settings.sw`, has `isFullScreen=true`. At startup it asks DirectDraw for a 640×480 fullscreen mode. Many current GPU and monitor combinations, especially 1440p and 4K, don't offer 640×480 at all (the test system's lowest mode was 800×600). When the mode switch fails, the game falls back to a 640×480 window **and saves "windowed" in its save data**, so every later launch is windowed too.

TeknoParrot's *DisplayMode* setting, Borderless Gaming, and similar tools don't help because the game makes this decision itself. dgVoodoo2's DirectDraw wrapper didn't help either: the game ran through it but stayed windowed.

### Fix (NVIDIA Control Panel)

1. Open **NVIDIA Control Panel**, then go to **Display → Adjust desktop size and position**.
2. On the **Scaling** tab:
   - Select **Aspect ratio**.
   - Set **Perform scaling on:** to **GPU**.
   - Tick **Override the scaling mode set by games and programs**.
   - Click **Apply**.
<img width="419" height="338" alt="image" src="https://github.com/user-attachments/assets/caf3ded8-a7ce-47ac-9b96-d32e9d1ff658" />

3. Go to **Display → Change resolution → Customize… button**, tick **Enable resolutions not exposed by the display**, then **Create Custom Resolution**. Add **640 × 480**, 32-bit, at your normal refresh rate (e.g. 60 Hz). Test it and save it.
<img width="371" height="364" alt="image" src="https://github.com/user-attachments/assets/768611a8-465d-4828-b549-843a5fd36bef" />

4. **Reset the game's saved "windowed" setting** (only needed if the game has already fallen back to windowed). Inside the game folder there's a `TeknoParrot` subfolder holding the game's save data in a folder with a long hex name ending in `_000`. Rename that folder (for example add `.bak`), or delete the folder outright since TP will recreate it anyway. The game starts from its defaults again. This also resets high scores and operator settings stored there.
5. In TPUI Game Settings, ensure the game is set to "Fullscreen". Launch the game through TeknoParrot. It switches to 640×480 fullscreen, and the GPU scales it to fill the screen with the 4:3 aspect ratio kept.

> AMD and Intel users: the same idea should apply (enable GPU scaling and/or add a custom 640×480 resolution in AMD Software or Intel Graphics Command Center), but this hasn't been tested.

---

## Part 3 – Font files stay locked after the game closes

After playing, the two fonts in the game's `font` folder (`F5AJCFDK.TTF`, `F5AJCFR7.TTF`) can't be deleted or moved until you reboot. They appear to be held by `System` and `svchost.exe`.

**Why:** at startup the game installs both fonts **for the whole Windows session** with `AddFontResourceA("./font/…TTF")`, not as fonts private to the game. Windows' font engine (inside the `System` process) and the Font Cache service (`svchost.exe`) then hold the files open. The game calls `RemoveFontResourceA` only on a clean shutdown, and under TeknoParrot it's always terminated instead, so that call never runs. Every launch adds another registration: one test machine had 25 per font after a day of testing. The files stay locked until each registration is removed, or until you sign out or reboot.

**Fix (no reboot):** with the game closed, run `Unlock-DragonDanceFonts.ps1` from the game folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\Unlock-DragonDanceFonts.ps1
```

It calls `RemoveFontResourceW` on each font until no registrations are left, then broadcasts `WM_FONTCHANGE`, which is what the game's own shutdown code would have done. The files are released immediately. For a font folder somewhere else, add `-FontDir "<path to font folder>"`.

<details>
<summary>Unlock-DragonDanceFonts.ps1</summary>

```powershell
param([string]$FontDir = (Join-Path $PSScriptRoot 'font'))
Add-Type -Namespace DDFont -Name Native -MemberDefinition @'
[DllImport("gdi32.dll", CharSet = CharSet.Unicode)] public static extern bool RemoveFontResourceW(string path);
[DllImport("user32.dll")] public static extern IntPtr SendMessageTimeoutW(IntPtr hWnd, uint msg, IntPtr wParam, IntPtr lParam, uint flags, uint timeout, out IntPtr result);
'@
$fonts = Get-ChildItem -LiteralPath $FontDir -Filter *.ttf -ErrorAction Stop
foreach ($f in $fonts) {
  $n = 0
  while ($n -lt 1000 -and [DDFont.Native]::RemoveFontResourceW($f.FullName)) { $n++ }
  Write-Host ("{0}: removed {1} registration(s)" -f $f.Name, $n)
}
$r = [IntPtr]::Zero
[void][DDFont.Native]::SendMessageTimeoutW([IntPtr]0xffff, 0x1D, [IntPtr]::Zero, [IntPtr]::Zero, 2, 1000, [ref]$r)
Write-Host "Done. The font files can now be moved or deleted."
```

</details>

---
