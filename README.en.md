# Full-screen CarPlay on the XC90 in five steps

Tested on a Malaysian right-hand-drive MY2019 XC90 T8 · [简体中文](README.md)

**[Get both installers in one ZIP](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/download/my-rhd-2026.12.29-guide.2/XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip)** · [Save the step-by-step image](docs/quick/XC90-5-steps-en.png) · [PDF, English on page 2](docs/quick/XC90-Fullscreen-CarPlay-Quick-Guide-ZH-EN.pdf#page=2) · [Full guide and fixes](INSTALL.en.md)

> Start with **Sensus IHU 3.2 and working factory wired CarPlay**. Stop if Plex, Lysview or another full-screen app is installed. Unofficial software can permanently damage the unit. Park in P, set the parking brake and ensure stable power.

## 1　Extract the ZIP and copy two items

Back up the drive. Open the extracted **USB** folder. Copy the **file and the entire CarPlay folder** to the top level of the FAT32 drive. [Format on Mac or Windows](INSTALL.en.md#fat32)

<img src="docs/quick/files-en.png" alt="Place Homebrew_v1.6.0.vbf at the drive root. Keep CarPlay-Full-0.5.1.vbf inside CarPlay." width="530">

If Homebrew 1.6.0 already opens, copy only the `CarPlay` folder. Insert the drive and [skip to step 4](#offline).

## 2　Install Homebrew through the white-framed port

Unplug your phone and wireless adaptor. Start the car and insert the drive. Tap **Update** only for the **Gracenote** prompt from this kit. Leave the power on and the drive connected until complete.

<img src="docs/quick/port-en.png" alt="Diagram of the white-framed USB port in the centre armrest and the Update button on the Gracenote prompt." width="530">

## 3　Let the car sleep and find Homebrew

Leave USB in. Once finished, switch off and lock the car. Take the key away for about five minutes. Restart, **swipe right from Home** on this RHD car and scroll to the blue car icon.

<img src="docs/quick/wait-en.png" alt="Wait about five minutes, start the car and swipe from left to right on the home screen to find Homebrew." width="530">

> **The icon appeared after the second restart on this XC90.** If installed but missing, repeat the normal sleep and start once. If visible, continue. **Skip any repeat update.** [Still missing?](INSTALL.en.md#icon)

<a id="offline"></a>

## 4　Follow the yellow numbers in Homebrew

**Repositories → Install from USB → Open beside CarPlay → Install → Yes.** No internet needed. Use the green refresh button if the folder is missing. Confirm **CarPlay Full 0.5.1** only. Cancel on Replace or a conflict.

<img src="docs/quick/homebrew-steps.png" alt="Homebrew 1.6.0 desktop demo. Tap Repositories, Install from USB, Open beside CarPlay, Install beside CarPlay Full 0.5.1, then Yes. The green outline marks refresh." width="495">

When finished, tap **Close → Installed**. Remove the drive once CarPlay Full is listed and all writes have ended.

## 5　Open the app before connecting your iPhone

Leave the phone unplugged for one more sleep and restart. Open the purple **CarPlay Full** icon. Leave the driver map **Off**. Within two minutes, connect your iPhone by cable to the white-framed port.

<img src="docs/quick/phone-en.png" alt="Open CarPlay Full. Leave Map on the driver display Off. Plug in the phone after Connect the iPhone appears." width="530">

### What success looks like

<img src="docs/quick/xc90-apple-music.jpg" alt="Owner’s photo of Apple Music in the tall CarPlay view with Sensus status and climate controls still visible." width="290">

Music or maps should fill the centre. Daily use needs no USB drive. **Check reversing view, 360° and stock controls before driving.** Stop if anything fails. [Return to half-screen or uninstall](INSTALL.en.md#help)

---

Thanks to [aaayd for Homebrew 1.6.0](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0) and [nis057489 for CarPlay Full 0.5.1](https://github.com/nis057489/Sensus_Fullscreen_Carplay). The store demo uses the original UI with simulated data. The photo comes from the owner. This fork provides illustrated instructions and offline packaging.

[Noncommercial terms](licenses/SPAppstore/LICENSE.md) · [Source, checksums and credits](docs/verification.md) · [Upstream README](README.upstream.md) · [Contribute a report](CONTRIBUTING.md)

Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)
