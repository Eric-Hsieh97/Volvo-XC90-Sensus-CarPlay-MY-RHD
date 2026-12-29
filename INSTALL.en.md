# Full installation guide and troubleshooting

[Five illustrated steps](README.en.md) · [中文详细版](INSTALL.zh-CN.md) · [Original README](README.upstream.md)

**Malaysian-market MY2019 Volvo XC90 T8** · Right-hand drive · Sensus IHU 3.2 · Factory wired CarPlay enabled

Use one USB drive to install **Homebrew 1.6.0** on the car, then use it to install **CarPlay Full 0.5.1** offline. You won’t need a hotspot, a repository address or Terminal. Homebrew here is [aaayd’s Sensus app store](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0). There is nothing to install on your computer.

**[Download the tested USB kit with both installers](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/download/my-rhd-2026.12.29-guide.2/XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip)** · [Open the phone guide in English on page 2](docs/quick/XC90-Fullscreen-CarPlay-Quick-Guide-ZH-EN.pdf#page=2)

> **It took two restarts for the Homebrew icon to appear on this XC90.** After the first, the car listed it as installed but there was no icon. After a second normal sleep and start, the icon appeared. If you see it sooner, continue. **Skip any repeat update.**

![Diagram showing the factory CarPlay pane and the taller CarPlay view. The Sensus status and climate bars remain visible.](docs/guide/screen.png)

The owner saw both Waze navigation and Apple Music’s Now Playing page fill the central display area. The status and climate strips remained visible. The graphic is an illustration. Thanks to [nis057489 for CarPlay Full](https://github.com/nis057489/Sensus_Fullscreen_Carplay/blob/81d508be6bb0748cdb5a423283f75166843d1a45/README.md#using-it). This fork adds the guide and offline packaging. The apps are unchanged. “Malaysia” and “RHD” describe the car tested.

[Start here](#start) · [Missing Homebrew icon](#icon) · [Already have Homebrew](#offline) · [First connection](#phone) · [Troubleshooting](#help)

<a id="start"></a>

## Before you start

- [ ] **Factory wired CarPlay already works.** Plug your iPhone in with a data cable and check that the original half-screen view opens. This guide won’t activate CarPlay or add wireless support.
- [ ] **The car has Sensus IHU 3.2.** This is one owner’s experience. The model year, a factory map in the instrument cluster or a 360° camera cannot establish compatibility. Even 3.2 software builds vary. Stop for an Android head unit, an unknown version or an unsupported message.
- [ ] **No conflicting apps are installed.** Stop if you have Lysview, CarPlay Plus, another CarPlay Core app or Plex. [Plex](https://github.com/aaayd/SPAppstore-Repo/blob/2802d23083d1ae657dd5a13484d96595cacf1378/spappstore.json) and [this CarPlay Full package](https://github.com/nis057489/SPAppstore-Repo/blob/b4c346f084411c27926d7d4b7df9f4866aa5adf0/spappstore.json) share an application ID. Confirming a replacement could delete the other app and its data.

> [!CAUTION]
> This is unofficial community software. Volvo and Apple have not endorsed it. Apps can access the head unit, and installation can permanently damage it. Proceed only if you trust the files and accept that risk. Park safely before beginning and never operate the setup while driving. See the [Homebrew warning](https://github.com/aaayd/SPAppstore/blob/1.6.0/README.md), [CarPlay Full warning](README.upstream.md) and [Volvo’s safety guidance](https://www.volvocars.com/en-jo/support/car/xc90-twin-engine/18w46/article/5b78d70bc7e244b1c0a81f6f7b69c865/cf3f81d47f09c085c0a801512b62bfcc/).

## 1　Download and unpack on a computer

1. Get a spare USB drive you can erase, preferably 8–32 GB. Back it up. Have an iPhone data cable ready. A Mac or a Windows PC will do.
2. Click **Download the tested USB kit** above. If your browser has already unpacked the file, open the matching folder. On the [release page](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/tag/my-rhd-2026.12.29-guide.2), look under **Assets** for this file.

   ```text
   XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip
   ```

3. On Mac, double-click the ZIP. On Windows, right-click the ZIP and choose **Extract All**, then open the extracted folder.
4. Look for a folder called **`USB`**, the phone guide `START-HERE.pdf` and a `Credits` folder with source and licences. You will copy only **what is inside `USB`**.

**Can’t find USB?** If you see `qml`, `tests` or `app.conf`, you downloaded the source code. Go back to the kit link above. Skip the green **Code → Download ZIP** menu and the automatically generated **Source code** archives.

<a id="fat32"></a>

## 2　Prepare a FAT32 drive

**Formatting erases the selected drive.** Check the name and size first. Disconnect other external drives if possible. A clean USB drive with one FAT32 partition can go straight to step 3. The test car used a nominal 64 GB drive with one MBR/FAT32 partition. You can use a smaller one.

### Mac

1. Plug in the drive. Press `Command + Space`, search for **Disk Utility** and open it. Choose **View → Show All Devices**.
2. In the sidebar under **External**, identify the USB drive by size. Choose its top-level device. Leave the internal drive, Macintosh HD and any backup drives alone. If **Info** on the volume already shows **MS-DOS (FAT32)** and the layout is correct, skip formatting.
3. If you need to erase the USB, choose **Erase**. Name it `XC90USB`, choose **MS-DOS (FAT)** and set **Scheme** to **Master Boot Record**. If Scheme is missing, check whether you picked the physical USB device.
4. Recheck the target, then click **Erase → Done**. Select the new volume and verify **FAT32**. If unavailable, try an 8–32 GB drive. Avoid exFAT. Apple explains [format choices](https://support.apple.com/en-my/guide/disk-utility/dskutl1010/mac) and [partition schemes](https://support.apple.com/en-my/guide/disk-utility/dsku1c614201/mac).

### Windows

1. Go to **File Explorer → This PC**. Right-click the USB drive and choose **Properties**. If **File system** is FAT32 and the layout matches, keep it.
2. To format a backed-up drive, double-check its letter and size, right-click it, select **Format**, set **File system** to **FAT32**, name it `XC90USB` and click **Start**. If FAT32 is missing, try a smaller drive. Avoid NTFS and exFAT. See [Microsoft Disk Management](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/disk-management-in-windows).

## 3　Copy just two items

Open the extracted **`USB` folder**. Select the **`Homebrew_v1.6.0.vbf` file** and the **entire `CarPlay` folder**. Copy both. Open the USB drive and paste there. This first level of the drive is called the root.

![At the drive root keep Homebrew_v1.6.0.vbf and the CarPlay folder. Keep CarPlay-Full-0.5.1.vbf inside that folder.](docs/guide/usb.png)

- [ ] Open the drive. You should immediately see the **Homebrew file and CarPlay folder**. Seeing only `USB` or a long versioned folder means you copied one level too high.
- [ ] You see `CarPlay-Full-0.5.1.vbf` only after opening `CarPlay`. Keep it there. Sensus reads the first file, then Homebrew reads the one in the folder.
- [ ] There are no other `.vbf` files, old updates or rescue packages. **If Homebrew 1.6.0 already opens**, copy only the `CarPlay` folder and skip to step 6.

Mac users can press `Command + Shift + .` to show hidden files. If there are extra `.vbf` files starting with `._Homebrew` or `._CarPlay`, see [file checks](docs/verification.md) first. Press the same keys to hide them.

Eject the drive from your computer. Wait for it to disappear before unplugging it. Bring the drive, cable and iPhone to the car.

## 4　Install Homebrew in the car

![Homebrew icon with a small blue car above a mug on a beige background](docs/guide/homebrew.png)

1. Park in a safe, well-ventilated place. Select P and apply the parking brake. Disconnect the phone and any wireless adaptor, then start the car normally. Stop if the power supply is unstable, the car reports a low battery, the display is acting up or another update is running.
2. Open the centre armrest and plug the drive into the **white-framed USB port** you normally use for CarPlay. See [Volvo’s port guide](https://www.volvocars.com/en-bh/support/car/xc90-twin-engine/18w46/article/e31dfd53c7f6879bc0a81f6f4c0e7fd1/289bd43cc7f7f415c0a81f6f4f8e11f0/1188b3228c29775fc0a8cc72289d6aef/a2ea8c358f30b5ffc0a801517511d085/).
3. Only with this checked drive and the expected **Gracenote** prompt after insertion, tap **Update** as described in [the Homebrew instructions](https://github.com/aaayd/SPAppstore/blob/1.6.0/README.md#install). This prompt installs Homebrew. If the wording is different, the source unclear or the screen says it is already installed, pause and check.
4. **Wait for explicit completion.** Keep power stable and the drive connected. Do not switch off or lock the car during an update. Leave the drive in after completion.

**Checkpoint**　The car has confirmed completion. The icon may still be missing. You will install the full-screen app later.

<a id="icon"></a>

## 5　Let the car sleep and find Homebrew

1. **First restart.** Once the update has finished, switch off normally. Close the doors, lock the car and walk away with the key. The app author suggests about 4–5 minutes for sleep. Avoid opening the doors or unlocking during the wait. Return, unlock and start normally.
2. Briefly press **Home** below the centre display to return to the large tiles. On this right-hand-drive car, put your finger on the left of the screen and **swipe right →** to the app grid. Scroll all the way down. If you see **Homebrew** (the blue car above a mug), open it and go to step 6. See [Volvo’s RHD footnote](https://www.volvocars.com/en-jo/support/car/xc90-twin-engine/18w46/article/8d5ce21f8c14b3a6c0a8cc7221c68fd0/16c8c292c7e5c384c0a81f6f7f757087/d755db0b7ec0c6efc0a8015144008437/).
3. **No icon after the first start?** Close the notification shade. Check **Download Centre → My applications → Installed applications**. **Uninstall** next to Homebrew means it is already installed. Leave the button alone and ignore repeat update prompts.
4. **Second restart.** If Homebrew is installed but the icon is missing, check that nothing is writing. Repeat the normal switch-off, lock, full sleep and start in item 1. Check the app grid again. If still missing after two starts, record the prompt and installed list, then stop. Avoid repeated installs and factory resets.

![RHD diagram. Swipe from left to right on the home view and scroll through the app grid to find Homebrew.](docs/guide/swipe.png)

> **Owner’s field note**　After about five minutes locked with the drive inserted, the first start showed `Gracenote® data is already installed`. Download Centre listed Homebrew, yet the icon was missing even at the bottom of the app grid. **The icon appeared after the second restart.** These two starts relate to Homebrew installation. Sleep time can vary.

<a id="offline"></a>

## 6　Install CarPlay Full from the same USB drive

![CarPlay Full icon with a white phone and four arrows on a purple background](docs/guide/carplay-full.png)

1. Keep the USB drive connected. If you skipped step 4, park safely, disconnect your phone, power up and insert the drive with only the `CarPlay` folder.
2. Open **Homebrew**. If prompted to choose the IHU, select **3.2** only if confirmed. Skip Discover, hotspot setup and repository entry.
3. Tap **Repositories → Install from USB**.
4. Find the **CarPlay** folder and tap **Open** on its right. If missing, tap the **circular refresh arrow beside Close**. Still missing? Check the layout in step 3.
5. Confirm **CarPlay Full 0.5.1**. Tap **Install** on that row and confirm **Yes**. Cancel or go back if you see **Replace, Conflict, Not usable, Not supported**, a different app or a warning about deleting data.
6. Wait for completion. Close the USB list. Open Homebrew’s **Installed** tab and find **CarPlay Full 0.5.1**. Once all writes have finished, unplug the drive so you can use the white-framed port for your phone. See [Homebrew’s offline install notes](https://github.com/aaayd/SPAppstore/blob/1.6.0/docs/car-install.md#once-homebrew-is-on-the-unit-installing-from-a-stick-without-the-software-download).

**Where to tap.** Homebrew 1.6.0 rendered on a Mac with simulated data. Yellow marks the order. Green marks refresh.

<img src="docs/quick/step-repos.png" width="510" alt="1. Repositories   2. Install from USB">

<img src="docs/quick/step-folder.png" width="510" alt="3. CarPlay → Open">

<img src="docs/quick/step-package.png" width="510" alt="4. CarPlay Full 0.5.1 → Install">

<img src="docs/quick/step-confirm.png" width="510" alt="5. Yes">

**Checkpoint**　CarPlay Full is listed under Installed in Homebrew. You can leave the USB drive at home for everyday use.

<a id="phone"></a>

## 7　Open the app before connecting the phone

1. Keep the **iPhone unplugged**. Switch off, lock the car and allow a full sleep before starting again. This first-use restart for CarPlay Full is **separate from the two starts** in step 5.
2. From the app grid, open the purple **CarPlay Full** icon. `Connect the iPhone` means it is waiting. Keep **Map on the driver display** set to **Off**. This feature is experimental, even if the factory map works in the instrument cluster.
3. Within **two minutes** of opening the app, connect the iPhone to the white-framed port with a data cable. If asked to allow CarPlay, check that the car is yours before agreeing.
4. Open navigation or music. The view should extend above the original lower pane. Press Home to shrink it to a tile and tap that tile to return. For daily use, open **CarPlay Full** and use its view while running. See [the author’s first-use notes](https://github.com/nis057489/Sensus_Fullscreen_Carplay/blob/81d508be6bb0748cdb5a423283f75166843d1a45/README.md#using-it).

The left example is the app’s desktop preview before the cable is connected. The right photo is the owner’s XC90.

<img src="docs/quick/phone-off.png" alt="Connect the iPhone • Map on the driver display Off" width="40%"> <img src="docs/quick/xc90-apple-music.jpg" alt="XC90 Apple Music" width="30%">

### Check before driving

While parked, test touch, sound, calls, steering controls, the Sensus home screen and climate controls. If fitted, open the 360° view manually. Only when safe, with the surroundings clear and the brake firmly held, follow the owner’s manual to check reverse-camera takeover and parking indications. Return to P. Once the camera closes, check that the full-screen view returns. Repeat the checks on the next start. See [Volvo’s parking camera guide](https://www.volvocars.com/en-jo/support/car/xc90-twin-engine/18w46/article/3ecaabd4c7ea7793c0a81f6f0b7a9421/1d8dded48c2446fbc0a8cc7248022308/4b48936ac7ee3f2cc0a81f6f1d2bd796/2b0d142b8e5cc310c0a8015159420f17/).

**This report confirms the two full-screen views.** It does not verify 360° or reverse-camera behaviour, parking warnings, driver display projection, calls or long-term stability. Stop using the app if anything behaves unexpectedly. Never rely on faulty parking aids.

<a id="help"></a>

## Troubleshooting

| What you see | What to do |
| --- | --- |
| No USB prompt | With no update running, check FAT32, the white-framed port and the drive root. Mac users can also check for extra files starting with `._`. See [file checks](docs/verification.md). |
| Already installed or a newer version is installed | Start with the installed list in step 5. If Homebrew is absent, stop. Avoid renaming files or forcing an update. |
| Homebrew is in Download Centre but missing from the grid | Follow the second normal sleep and start in step 5. If it stays missing, save the message and pause. |
| Homebrew opens but CarPlay Full is missing | Open Repositories, Install from USB and the CarPlay folder. If the button says Reinstall, check Installed first. |
| Small view or tile only | Tap the tile. If still small, reconnect the cable once, then repeat step 7 if needed. |
| The factory CarPlay page is black | While the app is running the original view can stay black. Return to CarPlay Full. Stop using it if the whole unit goes blank, restarts repeatedly or affects cameras. |

**To try the factory half-screen again**, park, disconnect your iPhone and wait until any update has finished. Let the car sleep and start it without opening CarPlay Full. Connect the phone. To remove the app, use **Homebrew → Installed → CarPlay Full → Uninstall**. This deletes its saved data and leaves Homebrew installed. It cannot guarantee a full factory restoration. Seek qualified service for persistent problems.

## Credits and feedback

[Package provenance, checksums and source](docs/verification.md) · [Contribute a correction or field report](CONTRIBUTING.md) · [Preserved upstream README](README.upstream.md)

- [Homebrew / SPAppstore 1.6.0](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0) is aaayd’s unmodified first-install release, shared for noncommercial use under [PolyForm Noncommercial 1.0.0](licenses/SPAppstore/LICENSE.md). [Third-party notices](licenses/SPAppstore/THIRD-PARTY.md)
- [CarPlay Full 0.5.1](https://github.com/nis057489/SPAppstore-Repo/blob/b4c346f084411c27926d7d4b7df9f4866aa5adf0/spappstore.json) comes from nis057489. This fork packages the 16 unchanged files from the author’s ZIP in a Homebrew offline VBF. The VBF packaging is local to this fork. [GPLv2](LICENSE) · [Notices](licenses/CarPlay-Full/) · [CarPlay Core](https://github.com/nis057489/Sensus-CarPlay-Core)
- Thanks to Zephyre195 for Lysview, X119 and OpenIHU contributors, FFmpeg and everyone credited upstream. Contributions to this fork are welcome, including small documentation fixes and anonymised field reports.

Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)
