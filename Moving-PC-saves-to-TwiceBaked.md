You can carry your Brotato progress from the Steam version on a Windows PC over to TwiceBaked. A short PowerShell script packs your PC saves into a zip, and TwiceBaked's **Import saves…** reads it.

## Where Brotato keeps its saves on PC

```
%APPDATA%\Brotato\<your Steam ID>\
```

`<your Steam ID>` is a 17-digit number starting with `7656…`. Inside are:

| File | What it is |
|---|---|
| `save_v3_N.json` | Your progress for profile slot `N` |
| `run_v3_N.json` | A run in progress for slot `N` |
| `*.json.bak` | Brotato's own automatic backups |
| `settings.json` | Screen, audio and control settings |

## Why a plain zip of that folder won't import

On Android, TwiceBaked runs Brotato without a Steam ID, so the game saves to a folder named `user` instead. **Import saves…** also only accepts zips that carry the small `twicebaked-saves.json` file that **Export saves…** writes. The script below builds a zip with both.

## 1. Make the zip on your PC

1. Close Brotato on the PC, so the saves are complete.
2. Open **PowerShell** (Start menu → type `powershell`).
3. Paste the script below and press Enter.

```powershell
$src = Get-ChildItem "$env:APPDATA\Brotato" -Directory |
    Where-Object Name -match '^\d{17}$' | Select-Object -First 1
$tmp = "$env:TEMP\twicebaked-pc-saves"
Remove-Item $tmp -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory "$tmp\user" | Out-Null
Set-Content "$tmp\twicebaked-saves.json" '{"format":1}' -Encoding ascii -NoNewline
Get-ChildItem $src.FullName -File |
    Where-Object { $_.Name -notin 'settings.json','log.txt','steam_autocloud.vdf' -and $_.Extension -ne '.tmp' } |
    Copy-Item -Destination "$tmp\user"
tar -a -c -f "$HOME\Downloads\TwiceBaked-saves-from-PC.zip" -C $tmp twicebaked-saves.json user
```

This writes `TwiceBaked-saves-from-PC.zip` to your **Downloads** folder.

- **Left out of the zip:** `settings.json`, so your Android device keeps its own screen and control settings. The log and Steam Cloud's bookkeeping file are left out too.
- **Several Steam accounts on one PC:** the script takes the first Steam ID folder it finds. To pick a different one, replace the first line with `$src = Get-Item "$env:APPDATA\Brotato\<your Steam ID>"`.
- **Why `tar`:** older versions of Windows PowerShell's `Compress-Archive` write paths in the zip with backslashes, which Android doesn't read as folders. The `tar` built into Windows 10 and 11 writes them correctly.

## 2. Import it in TwiceBaked

1. Copy the zip to your Android device. Any route works: a USB cable, cloud storage, or a messaging app sent to yourself.
2. In TwiceBaked, close the game if it's running.
3. Go to **Settings → Saves → Import saves…** and pick the zip.
4. Confirm **Replace saves on this device?**

## Before you import

- **Import replaces, it doesn't merge.** Everything on the device is replaced by the zip: progress, runs and challenge completions.
- **Challenge completions don't come across from PC.** On PC, Brotato stores them as Steam achievements, not in the save folder. TwiceBaked keeps its own on the device, and an import from PC resets them.
- **Your current device saves are backed up first.** They're backed up to `Android/data/com.twicebaked.launcher/files/save-backups/`. To go back, import that backup zip.
- **Saves from a newer game version may not load on an older one.** If TwiceBaked runs an older Brotato branch than your PC, choose the matching branch on the home screen first.
