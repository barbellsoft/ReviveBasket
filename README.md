# ReviveBasket

ReviveBasket is a free Windows tool that gets back files you deleted from the Recycle Bin, after the bin was emptied. It finds them on the drive, shows their original names and folders, and copies the ones you pick to another drive. It only reads from the drive it searches.

This repository hosts the release builds and their checksums. It is a beta: please report problems (see below).

## Before you start: act quickly

When the Recycle Bin is emptied, Windows marks the space as free. Every new file written to that drive can take the place of a deleted one. On a system drive (C:) we saw a deleted file's record reused about one second after the bin was emptied.

- Stop saving, downloading or installing anything on that drive.
- If the deleted files were on C:, download and unzip ReviveBasket on a different drive, such as a USB stick, or on another PC and bring it over on a USB stick.
- Save the recovered files to a different drive. The program won't let you save to the drive you are searching.

## Download

Get `ReviveBasket-<version>.zip` from the [Releases](../../releases) page. Each release lists the SHA-256 checksum of the zip.

The program is not code-signed yet, so Windows SmartScreen or your antivirus may show a warning. Before you run it, check the zip against the published checksum. In PowerShell:

```powershell
Get-FileHash .\ReviveBasket-0.1.0.zip -Algorithm SHA256
```

Unzip it and keep the whole `ReviveBasket` folder together: `ReviveBasket.exe` needs the files next to it. There is nothing to install. Reading a drive directly needs administrator rights, so the program asks for them when it starts.

## How to use

1. Run `ReviveBasket.exe` and choose the drive the files were deleted from.
2. Click **Search**. The list shows each deleted file with its original location, size and deletion time.
3. Select the files you want, click **Browse...** to pick a folder on another drive, and click **Recover selected files**. Files are restored under their original names and folder structure.

The window is available in 11 languages (**Language** menu).

## What it can and cannot do

- Works on NTFS drives (internal disks, external disks and USB sticks formatted as NTFS) on Windows 10 and 11 (tested on Windows 11), including BitLocker drives that are unlocked.
- Finds files and folders that went through the Recycle Bin and were then emptied, or removed from the bin one at a time.
- Marks a file when its content looks blank or overwritten, so you know which ones may not open.
- Does not find files deleted with Shift+Delete, and does not read FAT32 or exFAT drives.
- On many SSDs, Windows erases freed space shortly after deletion (TRIM). The program warns you when the drive is an SSD; files from such a drive often come back empty.
- Recovery is never guaranteed. The longer the drive is used after emptying the bin, the less comes back.

## Report a problem

Open an issue in this repository. Include your Windows version, whether the drive is an SSD or a hard disk, and what the program showed.

## License

Copyright (c) 2026 Barbellsoft. All rights reserved.

Anyone, including companies and organizations, may use ReviveBasket free of charge on any number of computers. You may redistribute the original, unmodified zip free of charge. Don't modify it, wrap it in another installer or download manager, bundle it with other software or offers, or charge for it.

## Disclaimer

ReviveBasket is provided as is, with no warranty of any kind. Recovery is never guaranteed. You use the program at your own risk. The author is not liable for data loss or any other damage that results from using it. Keep backups of anything important.
