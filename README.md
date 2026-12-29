# XC90 全屏 CarPlay · 五步图解

马来西亚右舵 MY2019 XC90 T8 实测　·　[English](README.en.md)

**[下载两个安装包（一个 ZIP）](https://github.com/Eric-Hsieh97/Volvo-XC90-Sensus-CarPlay-MY-RHD/releases/download/my-rhd-2026.12.29-guide.2/XC90-MY-RHD-USB-1.6.0-0.5.1-Guide2.zip)**　[保存中文长图](docs/quick/XC90-5-steps-zh.png)　[双语 PDF](docs/quick/XC90-Fullscreen-CarPlay-Quick-Guide-ZH-EN.pdf)　[详细教程与排错](INSTALL.zh-CN.md)

> 适用前提是 **Sensus IHU 3.2、原厂有线 CarPlay 正常**。已装 Plex、Lysview 或其他全屏应用请停下。第三方软件可能永久损坏车机，请停车挂 P 挡、拉好驻车制动，确保供电稳定。

## 1　解压，只复制两项

先备份 U 盘。打开解压后的 **USB** 文件夹，把里面的**文件和整个 CarPlay 文件夹**复制到 FAT32 U 盘第一层。[Mac / Windows 格式化步骤](INSTALL.zh-CN.md#fat32)

<img src="docs/quick/files-zh.png" alt="U 盘第一层有 Homebrew_v1.6.0.vbf 和 CarPlay 文件夹。CarPlay-Full-0.5.1.vbf 放在文件夹内。" width="530">

已有 Homebrew 1.6.0 的车只复制 `CarPlay` 文件夹，插盘后跳到[第 4 步](#offline)。

## 2　插白框口，装 Homebrew

拔下手机和无线盒，启动车机，插入 U 盘。确认是本盘触发的 **Gracenote** 提示再点 **Update**。等更新完成，期间不关车、不拔盘。

<img src="docs/quick/port-zh.png" alt="示意图。使用中央扶手箱内带白框的 USB 口，在 Gracenote 提示里点 Update。" width="530">

## 3　锁车休眠，找商店图标

完成后**留着 U 盘**，正常关车锁门，带钥匙离开约 5 分钟。回来启动，从中控主页**向右滑**，上下找蓝色小车图标。

<img src="docs/quick/wait-zh.png" alt="锁车约 5 分钟，启动后在右舵车主页从左向右滑，找 Homebrew 图标。" width="530">

> **本车第二次重启才出现 Homebrew 图标。** 第一次已安装却没图标，就再正常锁车休眠、启动一次。已有图标就继续，**不用重复更新**。[仍找不到？](INSTALL.zh-CN.md#icon)

<a id="offline"></a>

## 4　打开 Homebrew，按黄框点

**Repositories → Install from USB → CarPlay 旁的 Open → Install → Yes**。无需联网。找不到文件夹时点绿框刷新。只装 **CarPlay Full 0.5.1**，出现 Replace 或冲突就取消。

<img src="docs/quick/homebrew-steps.png" alt="Homebrew 1.6.0 桌面演示。依次点右上角 Repositories、右侧 Install from USB、CarPlay 行的 Open、CarPlay Full 0.5.1 的 Install、确认页 Yes。绿色圆箭头用于刷新。" width="495">

安装完成后点 **Close → Installed**。看到 CarPlay Full 且写入结束，再拔 U 盘。

## 5　先开全屏应用，再接手机

不接手机，另做一次锁车休眠并重启。先打开紫色 **CarPlay Full**，仪表地图保持 **Off**。两分钟内用线把 iPhone 接到白框口。

<img src="docs/quick/phone-zh.png" alt="打开 CarPlay Full，看到 Connect the iPhone 后再插线。Map on the driver display 保持 Off。" width="530">

### 实车效果

<img src="docs/quick/xc90-apple-music.jpg" alt="车主实拍。Apple Music 占满中控主要区域，上方保留状态栏，下方保留空调栏。" width="290">

音乐或地图占满中间区域就成功了。日常不用再插 U 盘。**开车前另查倒车影像、360° 和原车功能**，有异常先停用。[恢复半屏与卸载](INSTALL.zh-CN.md#help)

---

感谢 [aaayd 的 Homebrew 1.6.0](https://github.com/aaayd/SPAppstore/releases/tag/1.6.0) 和 [nis057489 的 CarPlay Full 0.5.1](https://github.com/nis057489/Sensus_Fullscreen_Carplay)。商店图用原版界面和模拟数据演示，实车照由车主提供。此 Fork 提供图解及离线封装。

[非商业许可](licenses/SPAppstore/LICENSE.md) · [源码、校验与署名](docs/verification.md) · [原说明](README.upstream.md) · [车友反馈](CONTRIBUTING.md)

Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)
