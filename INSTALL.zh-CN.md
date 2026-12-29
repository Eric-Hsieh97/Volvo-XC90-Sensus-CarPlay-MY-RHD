# 详细安装与排错

[返回五步图解](README.md) · [English manual](INSTALL.en.md) · [上游原说明](README.upstream.md)

马来西亚版 **MY2019 Volvo XC90 T8 右舵车** · Sensus IHU 3.2 · 原厂有线 CarPlay 已开通

用一只 U 盘，先装车机应用商店 **Homebrew 1.6.0**，再用它离线装 **CarPlay Full 0.5.1**。上车后不用联网、输入仓库地址或写命令。这里的 Homebrew 是 [aaayd 的 SPAppstore](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0)，Mac 上不用装同名工具。

**[下载实测版安装包 ZIP，内含两份安装文件](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/download/my-rhd-2026.12.29-guide.2/XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip)**　·　[在手机上看分步图解](docs/quick/XC90-Fullscreen-CarPlay-Quick-Guide-ZH-EN.pdf)

> **这台车重启两次才看到 Homebrew 图标。** 第一次已显示安装完成，应用页却找不到它。再正常锁车休眠、启动一次，图标就出现了。第一次就看到了可以直接继续，**不用再点更新**。

![示意图。原厂 CarPlay 在下半屏。全屏后，地图或音乐占据中间区域，上方状态栏与下方空调栏保留。](docs/guide/screen.png)

这台车实测看到了竖屏 Waze 导航和 Apple Music 播放页，顶部状态栏、底部空调栏仍在。图片是示意图。感谢 [nis057489 的 CarPlay Full](https://github.com/nis057489/Sensus_Fullscreen_Carplay/blob/81d508be6bb0748cdb5a423283f75166843d1a45/README.md#using-it)。本 Fork 给车友提供双语教程和离线封装，应用代码保持原样。“马来西亚、右舵”描述的是实测车辆。

[首次安装](#start) · [找不到 Homebrew 图标](#icon) · [已有商店，直接装全屏](#offline) · [首次连接手机](#phone) · [排错](#help)

<a id="start"></a>

## 先看这三项

- [ ] **原厂有线 CarPlay 正常。** 先用线接上 iPhone，确认半屏 CarPlay 能打开。本教程不能开通原厂功能，也不会增加无线 CarPlay。
- [ ] **确认车机是 Sensus IHU 3.2。** 本文只记录这一台车。车型年、仪表能显示地图或有 360° 影像，单凭这些无法判断兼容性。即使同为 3.2，软件也可能不同。安卓车机、型号不明或提示不支持时请停下。
- [ ] **没有其他全屏方案或冲突应用。** 已装 Lysview、CarPlay Plus、其他基于 CarPlay Core 的应用或 Plex，先停下。[Plex](https://github.com/aaayd/SPAppstore-Repo/blob/2802d23083d1ae657dd5a13484d96595cacf1378/spappstore.json) 和[这一版 CarPlay Full](https://github.com/nis057489/SPAppstore-Repo/blob/b4c346f084411c27926d7d4b7df9f4866aa5adf0/spappstore.json) 使用同一应用编号。确认替换可能删除原有应用和数据。

> [!CAUTION]
> 这是车友分享的第三方软件，未经 Volvo 或 Apple 认证。安装有导致车机失效甚至永久损坏的风险，应用能访问车机。只在认可来源并接受风险后操作。全过程在安全地点停车完成，行驶中不要操作。参阅 [Homebrew 风险说明](https://github.com/aaayd/SPAppstore/blob/1.6.0/README.md)、[CarPlay Full 风险说明](README.upstream.md)和 [Volvo 驾驶安全提示](https://www.volvocars.com/en-jo/support/car/xc90-twin-engine/18w46/article/5b78d70bc7e244b1c0a81f6f7b69c865/cf3f81d47f09c085c0a801512b62bfcc/)。

## 1　电脑上下载并解压

1. 准备一只**已备份、可以清空**的 U 盘，建议用 8–32 GB，另备一条能传数据的 iPhone 线。Mac 和 Windows 任选其一。
2. 点上方的 **下载实测版安装包**。若浏览器已自动解压，直接打开同名文件夹。手动下载时，认准 [发布页](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/tag/my-rhd-2026.12.29-guide.2) 的 **Assets** 中这个文件。
   ```text
   XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip
   ```

3. Mac 双击 ZIP。Windows 右键 ZIP，点 **全部解压缩 / Extract All**，再打开解压后的文件夹。
4. 你应该看到 **`USB` 文件夹**、`START-HERE.pdf`（可存到手机）和 `Credits`（许可与源码）。等会儿只用 `USB` **里面的内容**。

**找不到 USB 文件夹？** 如果看到 `qml`、`tests`、`app.conf`，你下载的是项目源码。返回上面的下载链接即可。无需点绿色 **Code → Download ZIP** 或 GitHub 自动生成的 **Source code**。

<a id="fat32"></a>

## 2　把 U 盘准备成 FAT32

**格式化会清空所选磁盘。** 先备份，再看名称和容量。建议先拔掉其他外接硬盘。已有干净的单分区 FAT32 U 盘就跳到第 3 步。这台车实际使用的是标称 64 GB、单分区 MBR / FAT32 的 U 盘，容量无需照搬。

### 在 Mac 上

1. 插入 U 盘，按 `⌘ 空格`，输入 **磁盘工具** 并打开。点 **显示 → 显示所有设备**。
2. 在左边的 **外置** 下，按容量认准 U 盘，选它最上层的设备名。请勿选择内置盘、Macintosh HD 或其他备份盘。已有卷可点 **信息**，若已是 **MS-DOS (FAT32)** 且布局正确，可直接复制。
3. 确认要清空该 U 盘后，点 **抹掉**。名称填 `XC90USB`，格式选 **MS-DOS (FAT)**，方案选 **主引导记录 / Master Boot Record**。看不到方案时，返回检查是否选中了最上层的外置设备。
4. 再核对一次所选设备，点 **抹掉 → 完成**。选新卷检查格式为 **FAT32**。如果没有合适的选项，换一只 8–32 GB 的盘。不要用 exFAT。可参考 Apple 的[格式选择](https://support.apple.com/en-my/guide/disk-utility/dskutl1010/mac)和[分区方案](https://support.apple.com/en-my/guide/disk-utility/dsku1c614201/mac)。

### 在 Windows 上

1. 打开 **文件资源管理器 → 此电脑**，右键目标 U 盘，选 **属性**，查看“文件系统”。已是 FAT32 且符合上面的布局就保留。
2. 需要格式化时，核对盘符和容量，备份后右键 **格式化**，文件系统选 **FAT32**，卷标填 `XC90USB`，再点 **开始**。找不到 FAT32 就换一只较小的盘。不要选 NTFS 或 exFAT。[微软磁盘管理说明](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/disk-management-in-windows)

## 3　只复制这两项

打开刚解压的 **`USB` 文件夹**。选中里面的 **`Homebrew_v1.6.0.vbf` 文件**和 **`CarPlay` 整个文件夹**，复制。打开 U 盘第一层空白处，粘贴。这个第一层就叫“根目录”。

![U 盘第一层只有 Homebrew_v1.6.0.vbf 和 CarPlay 文件夹。打开文件夹才看到 CarPlay-Full-0.5.1.vbf。](docs/guide/usb.png)

- [ ] 双击 U 盘就能看到 **Homebrew 文件和 CarPlay 文件夹**。如果先看到 `USB` 或一长串版本号文件夹，多套了一层。
- [ ] 打开 `CarPlay` 才看到 `CarPlay-Full-0.5.1.vbf`。两个文件不要并排放在第一层。首装时车机读第一层，第二次才由 Homebrew 打开子文件夹。
- [ ] 没有其他 `.vbf`、旧更新或救援包。**已经能打开 Homebrew 1.6.0** 的车只复制 `CarPlay` 文件夹，直接去第 6 步。

Mac 用户可按 `⌘ ⇧ .` 临时显示隐藏文件。如果看到 `._Homebrew` 或 `._CarPlay` 开头的额外 `.vbf`，先按[检查页](docs/verification.md)处理。再按一次可隐藏。

复制完成后在电脑上点 **弹出**，等图标消失再拔。上车时带上 U 盘、数据线和 iPhone。

## 4　上车先安装 Homebrew

![Homebrew 的米色图标，蓝色小车在杯子上方](docs/guide/homebrew.png)

1. 在安全、通风的地方停稳，挂 P 挡并拉好驻车制动。断开手机和无线转接盒，正常启动车机。供电不足、出现电量警告、车机异常或有其他更新进行时不要开始。
2. 打开中央扶手箱，找到平时有线 CarPlay 用的 **白框 USB 口**，插入 U 盘。两个口的车型可对照 [Volvo 接口说明](https://www.volvocars.com/en-bh/support/car/xc90-twin-engine/18w46/article/e31dfd53c7f6879bc0a81f6f4c0e7fd1/289bd43cc7f7f415c0a81f6f4f8e11f0/1188b3228c29775fc0a8cc72289d6aef/a2ea8c358f30b5ffc0a801517511d085/)。
3. 只在使用本教程核对过的 U 盘、插入后出现预期的 **Gracenote** 更新提示时，按[作者首装说明](https://github.com/aaayd/SPAppstore/blob/1.6.0/README.md#install)点 **Update / 更新**。这里安装的是 Homebrew。提示不同、来源不确定或显示已安装，先停下核对。
4. **看见进度后等到明确提示完成。** 写入期间保持供电，不拔盘、不关车、不锁车。完成后先把 U 盘留在车上。

**过关标志**　看到安装完成的提示。此时图标可能还没出现，也还没有装全屏应用。

<a id="icon"></a>

## 5　锁车休眠，找 Homebrew 图标

1. **第一次重启。** 确认更新完成，再正常关车，关好车门，锁车，带钥匙离开。按作者建议等约 4–5 分钟，让车机充分休眠。期间不要反复开门或解锁。回来解锁并正常启动车机。
2. 短按中控屏下方的 **Home 主页键** 回到有几个大卡片的主页。马来西亚右舵车把手指放在屏幕左边，**向右滑 →**，到应用图标页，再上下滚动到底。看到米色杯子上的蓝色小车 **Homebrew** 就点开，去第 6 步。[Volvo 右舵滑动方向见脚注](https://www.volvocars.com/en-jo/support/car/xc90-twin-engine/18w46/article/8d5ce21f8c14b3a6c0a8cc7221c68fd0/16c8c292c7e5c384c0a81f6f7f757087/d755db0b7ec0c6efc0a8015144008437/)
3. **如果第一次没有图标**，先收起通知栏，查看 **Download Centre（下载中心）→ My applications（我的应用）→ Installed applications（已安装的应用）**。如 Homebrew 旁有 **Uninstall（卸载）**，说明它已经装上。不要点卸载，也不要再点更新。
4. **第二次重启。** 如果已经装上却没有图标，在没有写入时，再照第 1 项正常关车、锁车、离开，等充分休眠后启动。回到应用页找。两次都找不到就停下，记录提示和已安装列表，不要连续重装或恢复出厂。

![右舵车从中控主页向右滑，打开应用页，再上下滚动找 Homebrew](docs/guide/swipe.png)

> **车主实测记录**　第一次留着 U 盘锁车约 5 分钟，重新启动后看到了 `Gracenote® data is already installed`。下载中心已有 Homebrew，应用页一直滑到底也没有它。**第二次重启后图标才出现。** 这里数的是 Homebrew 首装后的两次启动。每辆车休眠时间可能不同。

<a id="offline"></a>

## 6　用 Homebrew 离线安装 CarPlay Full

![CarPlay Full 的紫色图标，白色手机里有四个箭头](docs/guide/carplay-full.png)

1. 让 U 盘保持插入。若前面跳过首装，先在停车状态下断开手机、启动车机，插入只含 `CarPlay` 文件夹的盘。
2. 点 **Homebrew**。如提示选择 IHU，只有确认是 3.2 才选 **3.2**。无需连热点、添加仓库或点 Discover。
3. 点 **Repositories（仓库）→ Install from USB（从 U 盘安装）**。
4. 找到 **CarPlay** 文件夹，点它右边的 **Open（打开）**。没有文件夹就点 **Close 旁边的圆形刷新箭头**，仍没有就返回第 3 步检查。
5. 核对显示的是 **CarPlay Full 0.5.1**，点这一行的 **Install（安装）**，再确认 **Yes（是）**。看到 **Replace、Conflict、Not usable、Not supported**、其他应用名或要求删除数据，点取消或返回。
6. 等安装完成，关闭 USB 文件列表，在 Homebrew 的 **Installed（已安装）** 里找到 **CarPlay Full 0.5.1**。确认没有写入后，拔下 U 盘，把白框口留给手机。[Homebrew 离线安装说明](https://github.com/aaayd/SPAppstore/blob/1.6.0/docs/car-install.md#once-homebrew-is-on-the-unit-installing-from-a-stick-without-the-software-download)

**按钮位置对照**　商店 1.6.0 的 Mac 桌面演示采用模拟数据。按黄色数字依次操作。绿色框只用于刷新。

<img src="docs/quick/step-repos.png" width="510" alt="1. Repositories   2. Install from USB">

<img src="docs/quick/step-folder.png" width="510" alt="3. CarPlay → Open">

<img src="docs/quick/step-package.png" width="510" alt="4. CarPlay Full 0.5.1 → Install">

<img src="docs/quick/step-confirm.png" width="510" alt="5. Yes">

**过关标志**　Homebrew 的 Installed 页列出 CarPlay Full。以后日常使用不需要插这只 U 盘。

<a id="phone"></a>

## 7　首次连接，先开应用再插手机

1. 保持 **iPhone 未连接**，正常关车、锁车，等车机充分休眠再启动。这次是全屏应用首次使用前的准备，**另算一次**，与第 5 步等商店图标的两次重启分开。
2. 在车机应用页点紫色 **CarPlay Full**。若出现 `Connect the iPhone`，说明它正在等手机。**Map on the driver display（仪表地图）保持 Off**。这是实验功能，原厂仪表能显示地图也无需开启它。
3. 打开应用后尽量在 **2 分钟内**，用数据线将 iPhone 接到白框口。若手机要求授权 CarPlay，确认是自己的车再允许。
4. 打开导航或音乐。画面应由下半屏扩展到中控主要区域。按一下中控主页键可缩回卡片，点卡片回全屏。以后直接打开 **CarPlay Full**，运行时从这里看 CarPlay。[作者使用说明](https://github.com/nis057489/Sensus_Fullscreen_Carplay/blob/81d508be6bb0748cdb5a423283f75166843d1a45/README.md#using-it)

左图为接线前的应用桌面演示，右图为车主的 XC90 实拍。

<img src="docs/quick/phone-off.png" alt="Connect the iPhone • Map on the driver display Off" width="40%"> <img src="docs/quick/xc90-apple-music.jpg" alt="XC90 Apple Music" width="30%">

### 开车前单独检查

先停车确认触摸、声音、通话、方向盘按键、原车主页和空调。配有 360° 的车还应当手动打开全景影像。确认周围完全安全、持续踩住刹车时，才按原车手册检查倒车影像接管和泊车提示，回到 P 挡。等影像退出后看全屏能否恢复。下次启动车机后再检查一次。[Volvo 泊车摄像头说明](https://www.volvocars.com/en-jo/support/car/xc90-twin-engine/18w46/article/3ecaabd4c7ea7793c0a81f6f0b7a9421/1d8dded48c2446fbc0a8cc7248022308/4b48936ac7ee3f2cc0a81f6f1d2bd796/2b0d142b8e5cc310c0a8015159420f17/)

**本次确认的是两种全屏画面。** 360°、倒车接管、泊车提示、仪表投射、通话和长期稳定性没有逐项验证。出现异常时停用，不要依赖异常的影像或提示倒车。

<a id="help"></a>

## 卡在哪一步？

| 看到的情况 | 接下来做什么 |
| --- | --- |
| 插盘没反应 | 无写入时回电脑检查 FAT32、白框口和第一层文件。Mac 还应检查是否多出 `._` 开头的同名文件。详见[文件检查](docs/verification.md)。 |
| 显示已装或版本较新 | 先看第 5 步的已安装列表。没有 Homebrew 记录就停下，不改文件名，不强制覆盖。 |
| 下载中心有 Homebrew，应用页没有 | 按第 5 步正常再休眠启动一次。第二次仍没有就保留提示，暂停操作。 |
| 看得到 Homebrew，看不到全屏应用 | 在它的 Repositories 里点 Install from USB，再打开 CarPlay 文件夹。看见 Reinstall 时先查 Installed。 |
| 画面仍小、只在卡片里 | 先点卡片。仍小就重接一次数据线，再不行重做第 7 步。 |
| 原厂 CarPlay 页面黑屏 | 全屏应用运行时原厂页面可能是黑的，先回 CarPlay Full。整个车机黑屏、频繁重启或影像异常时立即停用。 |

**想先回原车半屏**　停车断开手机，确保没有正在进行的更新，正常锁车休眠后启动，先不打开 CarPlay Full，再接手机。若决定卸载，在 **Homebrew → Installed → CarPlay Full → Uninstall** 操作。这会删除该应用及数据，Homebrew 仍保留，也不保证车机完全恢复。异常持续请联系专业维修人员。

## 来源与交流

[两份包的来源、校验和对应源码](docs/verification.md) · [车友反馈和贡献方式](CONTRIBUTING.md) · [保留的上游说明](README.upstream.md)

- [Homebrew / SPAppstore 1.6.0](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0) 是 aaayd 发布的原版首装文件，按 [PolyForm Noncommercial 1.0.0](licenses/SPAppstore/LICENSE.md) 供非商业使用。[第三方声明](licenses/SPAppstore/THIRD-PARTY.md)
- [CarPlay Full 0.5.1](https://github.com/nis057489/SPAppstore-Repo/blob/b4c346f084411c27926d7d4b7df9f4866aa5adf0/spappstore.json) 由 nis057489 发布。本 Fork 将作者 ZIP 中的 16 个文件原样封装为 Homebrew 离线包。此 VBF 由本 Fork 提供。[GPLv2](LICENSE) · [署名和第三方许可](licenses/CarPlay-Full/) · [CarPlay Core](https://github.com/nis057489/Sensus-CarPlay-Core)
- 感谢 Zephyre195 的 Lysview、X119 和 OpenIHU 贡献者、FFmpeg 以及原项目列出的所有开发者。欢迎通过本 Fork 的 Pull Request 补充步骤或匿名实测记录。

Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)
