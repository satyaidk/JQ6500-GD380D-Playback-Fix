# JQ6500-16P sold with a GD380D chip — fix silent MP3 playback on Windows

[Open the illustrated PDF guide](output/pdf/GD380D-Playback-Guide.pdf) · Four printable pages with Windows examples, a board diagram and the K1–K5 button test.

Plugged in a 16-pin MP3 board and saw a small USB drive instead of a CD-ROM with `MusicDownload.exe`? Already formatted it, copied songs, and heard nothing when you pressed a button?

On our **HW-896V2.0.2** board, playback worked after we copied four ordinary MP3s **one at a time to the top level of the USB drive**, safely ejected it, disconnected the PC, and tested the buttons with standalone power. We kept the existing FAT12 filesystem. We never flashed firmware or installed an uploader.

> [!IMPORTANT]
> **Check the chip before trying a rescue tool.** Several boards are sold as “JQ6500-16P.” This guide covers the GD380D version that Windows recognizes as a writable USB disk. If Windows asks you to format or initialize a drive, cancel the prompt.

[Identify your board](#1-identify-your-board) · [Copy the tracks](#4-copy-one-track-at-a-time) · [Troubleshooting](#troubleshooting) · [What we tested](#what-we-tested)

## 1. Identify your board

With power disconnected, read the marking on the large black chip near the micro-USB socket. Check the white lettering on the blue circuit board too. A phone camera with side lighting can help.

| Where to look | Our working example |
| --- | --- |
| Main chip | `GD380D-QS` |
| Printed board revision | `HW-896V2.0.2` |
| Windows Device Manager → Disk drives | `GD3800B USB Device` |
| File Explorer → This PC | Removable drive, about 3.97 MiB usable |
| Optional USB hardware ID | `VID_4447&PID_4A4B` |

The chip marking and the name Windows displays can differ. The USB ID and capacity are clues, not proof of the board model. [The matching product page](https://www.hestore.eu/en/prod_10045832.html) describes a 4 MB module that presents a USB drive.

**Stop here** if the chip says JQ6500, the device only appears as a CD-ROM, or you cannot identify the drive. The [JQ6500 rescue project](https://github.com/NikolaiRadke/JQ6500-rescue-tool) targets different hardware. Do not force its recovery image onto a GD380D.

## 2. Connect and protect your files

1. Disconnect external power. Use a **USB data cable** to connect the module to the PC.
2. Open **File Explorer → This PC**. Identify the new removable drive. Its letter may change every time you connect it. Open **Properties** to check the capacity. Never assume the drive is `D:`.
3. Open the drive. If it contains files, copy them to a folder on your PC and verify that the copies open. If you want to recover deleted files, **stop before writing anything**. New files can overwrite recoverable audio.
4. For a predictable button test, start with a drive containing no other audio. If you already have tracks, keep them unless you have verified a backup and intend to replace them. Leave Windows system folders alone.

If the drive already opens, leave its filesystem alone. No special driver, administrator terminal, virtual machine, or standalone uploader is needed for the normal copy steps.

## 3. Prepare your MP3s on the PC

Choose one of these options.

- **Your own audio** — Play each MP3 on the PC first. Make copies in a new local folder. Name them `001.MP3`, `002.MP3`, and so on in the order you want. Turn on **View → Show → File name extensions** in Windows 11, or **View → File name extensions** in Windows 10. Renaming a WAV or AAC file does not convert it to MP3.
- **Included button test** — On GitHub, choose **Code → Download ZIP**, extract the ZIP on your PC, and open [test-audio](test-audio/). The five short MP3s contain one through five beeps. You can start with just `001.MP3`. Keep the speaker away from your ears during the first test.

Check that the files fit in the free space. The five test tracks together take about 317 KiB. Use **either** the test files **or** your own tracks for the first run. Mixing both changes the button order.

## 4. Copy one track at a time

The [GD380D-M manual, pages 3–4](https://www.hestore.hu/prod_getfile.php?id=16709) maps K1–K5 to the order the tracks were copied. Numbering the files makes that order easy to follow.

1. Open your local folder and the module's drive in separate Explorer windows.
2. Copy **only** `001.MP3` directly into the drive. Wait for the copy to finish.
3. Copy `002.MP3` next. Repeat for each remaining file, one at a time. Avoid dragging the entire selection at once.
4. Open the drive again. The files should be visible immediately, without opening a folder. Compare their sizes with the PC copies. For an exact check, use the [optional PowerShell instructions](verification.md).

```text
Module drive
├── 001.MP3
├── 002.MP3
├── 003.MP3
├── 004.MP3
└── 005.MP3    (optional)
```

Copy the files themselves. Do not copy the ZIP, the enclosing folder, any ISO, or an EXE. Sorting the Explorer window or renaming tracks **after** copying does not reliably change button order.

## 5. Eject and test with standalone power

1. Close any player or window using the drive. Right-click the module drive and select **Eject**. Wait for Windows to confirm removal. If the drive is busy, close the application using it and try again.
2. Unplug the USB data cable from the PC. Use the board's normal standalone power supply and existing speaker and button connections.
3. Press K1 briefly, then try each connected button separately. With only the included test tracks loaded, expect the following results.

| Button | Track by copy order | Expected sound |
| --- | --- | --- |
| K1 | First | One beep |
| K2 | Second | Two beeps |
| K3 | Third | Three beeps |
| K4 | Fourth | Four beeps |
| K5 | Fifth | Five beeps |

If you loaded only four tracks, use K1–K4. If the test works, reconnect in USB mode, remove **only the test files you added**, then repeat steps 3–5 with your own MP3s.

**First time wiring a bare board?** Disconnect power before wiring and check the orientation against the [manual's pin diagram](https://www.hestore.hu/prod_getfile.php?id=16709). On this revision, a momentary button connects K1 to ground to trigger the first track. The speaker goes across SPK+ and SPK−. Keep SPK− separate from ground. Check the supply and speaker ratings in the manual for your exact board.

## Troubleshooting

| Symptom | What to check next |
| --- | --- |
| No new drive appears | Try a known data cable and a direct PC USB port. Look under **Device Manager → Disk drives**. If only a CD-ROM appears, recheck the controller marking. |
| Windows asks to format, shows RAW, or reports zero capacity | Cancel. This guide requires a readable, writable volume. Preserve any important data before investigating storage faults. |
| Files disappear after reconnecting | Check that you copied to the correct drive, waited for completion, and safely ejected. Compare hashes after reconnecting. Stop if files keep disappearing or the hashes differ. |
| Buttons are silent while connected to the PC | Eject and disconnect USB data, then test under standalone power. Playing a file in Windows tests the PC decoder only. |
| K1 is silent even with one test track | Check that the file is at the drive root. Check power, the K1 switch and ground connection against the board diagram. Observe the playback indicator when pressing K1. |
| The playback indicator responds but there is no sound | With power off, check the speaker and both speaker wires. Verify the output pins against the manual. |
| The wrong sound plays | Check for older tracks. Back up your files, then copy just the desired audio again in button order. |
| Beeps work but your audio does not | Try a short, genuine MP3 encoded at 44.1 kHz, stereo, 128 kbps constant bitrate. Keep the original. These are test settings, not a required format for every track. |

## What we tested

Our board had already been formatted. Windows reported **FAT12 with 1,024-byte clusters**. The visible drive contained no playable files when we inspected it.

1. We identified the USB device and saved two matching reads of the 4 MiB volume before making changes. A full image was a precaution for recovering deleted files. It is optional for an ordinary first upload.
2. We recovered four deleted MP3s locally. The owner then supplied four source MP3s. Their SHA-256 hashes matched the recovered audio exactly.
3. We copied the owner's original MP3s in alphabetical order as `001.MP3` through `004.MP3`, one file at a time. Each copy was flushed to storage and read back. All four matched the source bytes.
4. The owner confirmed playback. The successful upload used the original audio, without conversion. The included beep files are separate diagnostic samples, checked on a PC.

**What this result establishes** — This particular board played audio on its existing FAT12 volume even though the product documentation lists FAT16 and FAT32. We did not reformat it again, restore a virtual CD, or flash firmware. We did not isolate which earlier step caused the silence. The successful sequence is reproducible without claiming that a particular filename or filesystem fixes every board.
