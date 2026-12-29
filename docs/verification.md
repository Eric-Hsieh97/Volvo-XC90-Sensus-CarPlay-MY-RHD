# 文件检查与来源 · Files and provenance

[返回中文步骤](../README.md) · [English steps](../README.en.md) · [Release](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/tag/my-rhd-2026.12.29-guide.2)

**2026-12-29 · Malaysia · RHD · MY2019 XC90 T8 · Sensus IHU 3.2**

**图解第 2 版 · Illustrated guide, revision 2**　[原版存档 / Previous release](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/tag/my-rhd-2026.12.29)

本次仅更新教程和署名说明，两个 VBF 与原实车包逐字节相同。[Apple Music 照片](quick/xc90-apple-music.jpg)由车主许可用于本教程。商店画面来自 Homebrew 1.6.0 的原版界面和模拟数据，黄色数字标记点击位置。USB 口与操作手势为示意图。

Only the illustrated guide and credit notes changed in the ZIP. Both VBFs match the previous release byte for byte. The owner authorised the Apple Music photograph for this guide. Homebrew 1.6.0 was rendered on the desktop with simulated data and numbered guides. Port and gesture illustrations are schematic.

## 核对 U 盘 · Check the drive

用文件管理器打开 U 盘。第一次安装时，第一层只有一份 VBF。另一份必须在 CarPlay 里面。电脑可能隐藏文件扩展名，不用自己再加一遍 `.vbf`。如果商店早已安装，盘上只需第二项。

For a fresh install the drive has one VBF at its top level. Keep the other inside CarPlay. If your file manager hides extensions, avoid adding `.vbf` twice. With a working Homebrew 1.6.0, only the second item is needed.

| U 盘路径 · Drive path | 字节 · Bytes | 用途 · Purpose |
| --- | ---: | --- |
| `Homebrew_v1.6.0.vbf` | 814,024 | Sensus 首装商店 · Store first install |
| `CarPlay/CarPlay-Full-0.5.1.vbf` | 859,607 | 在 Homebrew 内打开 · Open in Homebrew |

### Mac 多出 `._` 开头的文件 · Extra Mac files

在 Finder 按 `Command + Shift + .` 可切换隐藏文件的显示。`._Homebrew_v1.6.0.vbf` 等是 macOS 可能写下的附加信息。保留真正的两个文件。没有这些额外的 `.vbf` 就跳过此项。

On a Mac, `Command + Shift + .` toggles hidden files. Files such as `._Homebrew_v1.6.0.vbf` may be AppleDouble metadata. Keep the two actual installers. Skip this section if no extra VBFs appear.

- **不用命令行**　如有 Windows 电脑，可在资源管理器里开启“显示隐藏的项目”，将名称以 `._` 开头的额外 VBF 移出 U 盘。切勿移动真正的安装文件。
- **Without Terminal**　On Windows, show hidden items in File Explorer and move only extra VBFs beginning with `._` off the stick. Keep the actual installers in place.

<details>
<summary>可选的 Mac 检查 · Optional Mac check</summary>

下面第一行只列出文件。如果看不到名为 `XC90USB` 的专用安装盘，请先核对卷名，不要操作其他盘。只有在这只盘已经备份、只用于本次安装且确有重复的 `._` 文件时，才需要清理。`dot_clean -m` 会清除所选目录下的 AppleDouble 附属文件。

The first command only lists files. Confirm the dedicated, backed-up installer volume is named `XC90USB`. If the name differs, stop and check the volume. Run the separate cleanup command only if unwanted `._` duplicates exist. It removes AppleDouble sidecars throughout the selected volume.

```sh
find /Volumes/XC90USB -iname '*.vbf' -print
```

可选清理后再检查 · Optional clean-up and recheck

```sh
dot_clean -m /Volumes/XC90USB
find /Volumes/XC90USB -iname '*.vbf' -print
```

</details>

## 校验 · Integrity

[安装包 SHA-256](../checksums/Release.sha256) · [两份文件 SHA-256](../checksums/USB.sha256)

比较同名文件的完整值。任何一项不同都先别安装，重新下载后再核对。校验只能发现文件是否有差异，不能证明软件对另一台车适用或安全。

Compare the complete digest for the matching file. If it differs, stop and download the kit again. Matching hashes check file identity. They do not establish vehicle compatibility or safety.

```text
80fa842d1a5612bcc6484dc02bef9004eca8ad73bd38d39c251ea03ac31031aa  XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip
be8c538045a59150fe5088bf8fc7db14c4b82b8b1af366da0eb465ec9c8d3056  USB/Homebrew_v1.6.0.vbf
ed5c04c1e66553585df02aa870cf1a553e43a89b88941694e0f08c435919f082  USB/CarPlay/CarPlay-Full-0.5.1.vbf
2453127264bc8862958244c8d643fd11d8c813f4582ac0b42d03fdbeb4414990  START-HERE.pdf
f7fcc78beb625b17941a8712f2865668408f731d181ad9176d6b4b5c63e6d728  Credits/CarPlay-Full-0.5.1-with-core.zip
```

<details>
<summary>可选的校验命令 · Optional read-only checks</summary>

Mac 终端进入解压目录后运行。可以先输入 `cd` 和一个空格，把含有 `USB` 的那层文件夹拖入窗口，按回车。第二行用于名为 XC90USB 的实物盘。

On Mac, open Terminal in the extracted folder containing `USB`. Type `cd` and a space, drag that folder into Terminal and press Return. The second command checks the physical drive named XC90USB.

```sh
shasum -a 256 -c Credits/SHA256-USB.txt
shasum -a 256 /Volumes/XC90USB/Homebrew_v1.6.0.vbf /Volumes/XC90USB/CarPlay/CarPlay-Full-0.5.1.vbf
```

Windows PowerShell 进入解压目录运行 · Run in the extracted folder on Windows

```powershell
Get-FileHash -Algorithm SHA256 -Path '.\USB\Homebrew_v1.6.0.vbf', '.\USB\CarPlay\CarPlay-Full-0.5.1.vbf' | Format-List Path, Hash
```

</details>

[中文详细版](../INSTALL.zh-CN.md) · [Detailed English instructions](../INSTALL.en.md)

## 实测范围 · Scope of the field test

- **车主确认**　首次更新完成，留盘锁车约五分钟。第一次启动时下载中心已列出 Homebrew，应用页未出现图标。再次正常重启后出现。之后车主确认安装成功，并展示 Waze 和 Apple Music 的竖屏界面。此记录没有验证每次休眠所需时长、全景或倒车功能、仪表地图和长期稳定性。
- **Owner report**　The first start after about five minutes locked with USB inserted showed Homebrew in Download Centre only. Its icon appeared on the second start. The owner confirmed success and showed Waze and Apple Music in the tall view. Sleep timing, cameras, instrument-cluster projection and long-term operation were not independently tested.
- **电脑核对**　原 U 盘为 MBR、单分区 FAT32，容量 61,933,092,864 字节。两份文件均与当时回读值一致。CarPlay Full 的 16 个应用文件已逐一与作者 ZIP 核对。未采集车机日志，未对其他车型作推断。
- **File checks**　The original drive was 61,933,092,864 bytes with one MBR/FAT32 partition. Both installer hashes match the USB readback. All 16 CarPlay Full files match the author’s ZIP. No head-unit logs are included. This is one vehicle report.

## 项目来源与许可 · Sources and licensing

**Homebrew 1.6.0** — [aaayd/SPAppstore 原版发布文件](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0) · [source tree](https://github.com/aaayd/SPAppstore/tree/bdb8cb1329524401183148f6fc4b11e5830e1ebf) · [PolyForm Noncommercial 1.0.0](../licenses/SPAppstore/LICENSE.md) · [其他组件 / Third parties](../licenses/SPAppstore/THIRD-PARTY.md)

Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)

Homebrew 及其图标按原许可用于非商业分享。The Homebrew installer and its icon retain their noncommercial terms. See the [licence](https://polyformproject.org/licenses/noncommercial/1.0.0) and the included notices before redistribution.

**CarPlay Full 0.5.1** — [nis057489 的应用目录 / app index](https://github.com/nis057489/SPAppstore-Repo/blob/b4c346f084411c27926d7d4b7df9f4866aa5adf0/spappstore.json) · [original app ZIP](https://github.com/nis057489/SPAppstore-Repo/blob/b4c346f084411c27926d7d4b7df9f4866aa5adf0/packages/0x000000DB-0.5.1.zip) · [GPLv2](../LICENSE) · [notices](../licenses/CarPlay-Full/)

`0x000000DB-0.5.1.zip` (424,264 bytes) · SHA-256 `7749b681b2eafef6699058cd440b7219bdd4377e6731cb9eeb53646bddbe4c68`

- 只做了 Homebrew 离线封装，保留作者应用内文件。源代码、构建说明和第三方许可已随下载包提供。原项目还有另一套编译与安装流程，请勿把两套步骤混用。
- This fork supplies the offline Homebrew container. The original app files and app icon are unchanged. The kit carries source, build instructions and third-party notices. Follow the fork guide for this package. The upstream README describes a separate build workflow.
- [CarPlay Full snapshot](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/81d508be6bb0748cdb5a423283f75166843d1a45) · [pinned CarPlay Core](https://github.com/nis057489/Sensus-CarPlay-Core/tree/cfc112a080e8433a178b9aaf8fbda6e5094c952a) · [preserved upstream README](../README.upstream.md)
- 打开 `Credits/CarPlay-Full-0.5.1-with-core.zip` 就能查看 243 份对应源码及项目文件，含固定版本的 `carplay-core` 和随附的 FFmpeg 文件。GitHub 自动生成的源码 ZIP 不会展开子模块。
- The complete source archive under `Credits` contains 243 files verified against the two Git trees, including the pinned core and its bundled FFmpeg files. GitHub’s automatic source archives omit submodule contents.

感谢原作者与贡献者。See the retained [CarPlay Full notice](../NOTICE.txt), [Core credits](../licenses/CarPlay-Full/carplay-core.txt), [OpenIHU notice](../licenses/CarPlay-Full/openihu.txt), [FFmpeg credits](../licenses/CarPlay-Full/ffmpeg-CREDITS) and [LGPL terms](../licenses/CarPlay-Full/ffmpeg-COPYING.LGPLv2.1). Please keep the corresponding source and notices with any shared copies.
