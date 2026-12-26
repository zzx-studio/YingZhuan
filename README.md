# 映转 · Windows 视频转换器

把视频拖进窗口，选好格式和分辨率，先看预计大小，再决定要不要转换。支持批量处理，视频留在电脑上。

**[下载 Windows 64 位安装包](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-Setup.exe)**　·　[版本与校验文件](https://github.com/zzx-studio/YingZhuan/releases/latest)　·　[使用说明](GUIDE.md)

![映转深色主界面](preview.png)

## 安装

1. 在 Windows 10 或 11 的 64 位电脑上下载并打开 `YingZhuan-2.0.0-Setup.exe`。需要 .NET Framework 4.8 或更高版本。
2. 点击安装。安装器会联网下载约 110 MB 的 FFmpeg 组件并校验文件，安装完成后可以断网转换。
3. 打开桌面的「映转 - 视频转换器」，把一个或多个视频拖进窗口。

安装包未做代码签名。可在发布页下载 `SHA256SUMS.txt`，与 PowerShell 的 `Get-FileHash .\YingZhuan-2.0.0-Setup.exe -Algorithm SHA256` 输出核对。

## 选好参数再转换

- **格式**　MP4、MKV、MOV、WebM、AVI。日常使用可以先试 MP4。
- **尺寸**　保留原始尺寸，或选择 360p、480p、720p、1080p、1440p、2160p。按短边等比缩放，竖屏视频保持竖屏。
- **大小**　切换画面尺寸、视频码率和音频选项后，查看单个文件和整批视频的大小预估。成品大小会随内容和编码变化。
- **确认与取消**　开始前可以返回修改。转换中确认取消默认丢弃本批次输出，可选择保留本批已经完整转换的文件。原视频和以前的成品不会被覆盖。

当前版本处理主视频和第一条音轨，不保留额外音轨或字幕轨。重要素材请保留原件。

## 关于此仓库

这里提供映转的正式安装包与说明，任何人均可免费下载和使用。程序在本机调用 [FFmpeg](https://ffmpeg.org/) 处理视频。安装器从 [Gyan 的 Windows 发行页](https://www.gyan.dev/ffmpeg/builds/) 或其 GitHub 镜像获取固定版本的转码组件。
