# 映转 · Windows 视频转换器

把视频拖进窗口，选好格式和分辨率，先看预计大小，再决定要不要转换。支持批量处理，视频留在电脑上。

## 下载

### 离线安装包（首选）

**[下载 YingZhuan-2.0.0-Offline-Setup.exe](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-Offline-Setup.exe)**

- 只需复制这一个 exe 文件，双击打开并点“安装”即可。安装和转换全程不需要联网，也不需要另外安装 FFmpeg。
- 已内置映转 2.0.0、FFmpeg 9.1 / FFprobe 及说明文档；安装到当前用户目录，无需管理员权限。
- 离线安装包校验：[YingZhuan-2.0.0-Offline-Setup.exe.sha256](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-Offline-Setup.exe.sha256)
- **第三方组件源代码资料：[YingZhuan-2.0.0-FFmpeg-Sources.zip](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-FFmpeg-Sources.zip)**

### 轻量版（原有在线安装包）

**[下载 YingZhuan-2.0.0-Setup.exe](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-Setup.exe)**　·　[校验文件 SHA256SUMS.txt](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/SHA256SUMS.txt)

- 轻量版仅在安装时联网下载 gyan.dev 的 FFmpeg 9.0.2（essentials 64 位静态版）并校验，安装完成后即可断网转换。
- 两个安装包的主程序同为映转 2.0.0：离线版内置 FFmpeg-Builds 9.1，轻量版使用 gyan.dev 的 9.0.2。网络不稳时建议直接选用离线安装包。

[版本与校验文件](https://github.com/zzx-studio/YingZhuan/releases/latest)　·　[使用说明](GUIDE.md)

![映转深色主界面](preview.png)

## 安装

1. 使用 64 位 Windows 10 或 Windows 11，并已具备 .NET Framework 4.8 或更高版本。下载并打开 `YingZhuan-2.0.0-Offline-Setup.exe`（首选），或轻量版 `YingZhuan-2.0.0-Setup.exe`。
2. 离线版会先校验内嵌数据，再直接写入程序文件和转码组件，全程不联网，不需另装 FFmpeg；轻量版会联网下载 gyan.dev 的 FFmpeg 9.0.2 并校验，安装完成后可断网转换。
3. 打开桌面的「映转 - 视频转换器」，把一个或多个视频拖进窗口。

**安装程序未做数字签名**，Windows 可能提示“未知发布者”或显示 SmartScreen 提示。确认文件来源并核对校验值后再运行。离线版请用 PowerShell 执行 `Get-FileHash .\YingZhuan-2.0.0-Offline-Setup.exe -Algorithm SHA256`，与 `YingZhuan-2.0.0-Offline-Setup.exe.sha256` 核对；轻量版把文件名换成 `YingZhuan-2.0.0-Setup.exe`，与 `SHA256SUMS.txt` 核对。安装、升级、卸载步骤见[使用说明](GUIDE.md)。

## 系统要求

- 64 位 Windows 10 或 Windows 11（x64），不支持 32 位系统。
- 已具备 .NET Framework 4.8 或更高版本。
- 磁盘空间需能容纳安装包及安装后的程序、FFmpeg / FFprobe 组件。
- 离线安装包安装和转换均不联网；轻量版只在安装时联网下载一次组件。

## 选好参数再转换

- **格式**　MP4、MKV、MOV、WebM、AVI。日常使用可以先试 MP4。
- **尺寸**　保留原始尺寸，或选择 360p、480p、720p、1080p、1440p、2160p。按短边等比缩放，竖屏视频保持竖屏。
- **大小**　切换画面尺寸、视频码率和音频选项后，查看单个文件和整批视频的大小预估。成品大小会随内容和编码变化。
- **确认与取消**　开始前可以返回修改。转换中确认取消默认丢弃本批次输出，可选择保留本批已经完整转换的文件。原视频和以前的成品不会被覆盖。

当前版本处理主视频和第一条音轨，不保留额外音轨或字幕轨。重要素材请保留原件。

## 第三方独立程序与许可

映转在转换时以独立进程方式调用 `ffmpeg.exe` 和 `ffprobe.exe`，不链接它们的代码，也没有修改它们。

- **离线版**内置的是 **FFmpeg-Builds GPLv3** 构建的 64 位静态 Windows 版，版本标识 `n9.1-60-g6e8d120833`（`win64-gpl`，构建标签 `autobuild-2026-12-25-12-42`）。上游来源：[FFmpeg-Builds 发布页](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-12-25-12-42)、[FFmpeg 对应提交 6e8d120833](https://github.com/FFmpeg/FFmpeg/commit/6e8d120833)。按 **GPLv3** 分发，许可证全文随离线版安装到 `tools\FFmpeg-LICENSE.txt`，说明见 `docs\NOTICE.txt`、`docs\FFmpeg-README.txt`、`docs\FFmpeg-第三方说明.txt`。
- **轻量版**使用 [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) 提供的 FFmpeg 9.0.2 essentials 64 位静态构建，安装时下载并校验，同样按 **GPLv3** 分发。
- **离线版第三方组件源代码资料：[YingZhuan-2.0.0-FFmpeg-Sources.zip](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-FFmpeg-Sources.zip)**。其中整理了本次构建对应的 FFmpeg 源码、FFmpeg-Builds 构建脚本快照、补丁及已收集的上游组件源码归档，具体范围以压缩包内清单为准；它不包含映转程序源码，也不代表已囊括全部依赖或可独立重建全部组件。

## 关于此仓库

这里提供映转的正式安装包与说明，任何人均可免费下载和使用。**映转本身不是开源软件**，本仓库不包含映转的程序源码；GitHub 自动生成的“源代码”压缩包只包含这些下载页和说明，无需下载。程序在本机调用 FFmpeg 处理视频，不上传视频。
