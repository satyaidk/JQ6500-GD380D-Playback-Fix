# Optional verification in Windows PowerShell

[Back to the playback guide](README.md)

These checks read information only. They do not copy, delete, format, or flash anything. File Explorer is enough for the normal upload.

## Identify the USB disk

With the module connected, open PowerShell and run the following command on a recent Windows installation.

```powershell
pnputil /enum-devices /connected /class DiskDrive /relations
```

Look for `GD3800B USB Device`. The parent on the tested unit included `VID_4447&PID_4A4B`. If your Windows version lacks these options, open **Device Manager → Disk drives**. Double-click the USB device, select **Details**, and look at **Parent**. Avoid publishing your full device instance path because it can contain a serial number.

## Compare the files after copying

Open the folder on your PC that contains the numbered MP3s. Click the Explorer address bar, type `powershell`, and press Enter. Make sure the window opens in your **local source folder**. Paste the block below. Enter the module's drive letter when asked, for example `E`. Do not enter a folder name.

```powershell
& {
    $letter = (Read-Host 'Module drive letter only').Trim()
    if ($letter -notmatch '^[A-Za-z]$') { throw 'Enter one drive letter.' }
    $drive = [System.IO.DriveInfo]::new($letter)
    if (-not $drive.IsReady -or $drive.DriveType -ne 'Removable') {
        throw 'Expected a ready removable drive. Check File Explorer.'
    }
    if ($PWD.Drive.Name -eq $letter) { throw 'Start in the PC source folder.' }
    $sources = @(Get-ChildItem -File | Where-Object Name -Match '^00[1-5]\.mp3$' | Sort-Object Name)
    if ($sources.Count -eq 0) { throw 'No numbered MP3s found in the current PC folder.' }
    foreach ($file in $sources) {
        $dest = Join-Path $drive.RootDirectory.FullName $file.Name
        if (-not (Test-Path -LiteralPath $dest -PathType Leaf)) {
            Write-Output "MISSING  $($file.Name)"
            continue
        }
        $a = Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop
        $b = Get-FileHash -LiteralPath $dest -Algorithm SHA256 -ErrorAction Stop
        if ($a.Hash -eq $b.Hash) { Write-Output "MATCH    $($file.Name)" }
        else { Write-Output "DIFFER   $($file.Name)" }
    }
}
```

The check looks for `001.MP3` through `005.MP3` present in your local folder. If you uploaded only the first file, the remaining local tracks will be reported as missing. For a persistence test, safely eject, reconnect, and repeat with the current drive letter.

**MATCH** means the bytes agree. It cannot prove the button order or confirm speaker playback. **DIFFER** or an unexpected **MISSING** means you should recheck the drive and the source file before testing. Close PowerShell and return to [step 5](README.md#5-eject-and-test-with-standalone-power).
