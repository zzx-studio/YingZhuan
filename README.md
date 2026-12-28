# 啥都转 · Windows 离线转换工具

**[下载啥都转 3.0.1 离线安装包](https://github.com/zzx-studio/YingZhuan/releases/download/v3.0.1/ShaDouZhuan-3.0.1-Offline-Setup.exe)**　·　约 218 MB　·　[发布说明和校验文件](https://github.com/zzx-studio/YingZhuan/releases/tag/v3.0.1)　·　[使用指南](GUIDE.md)

原来的「映转」现在叫「啥都转」。把文件拖进窗口，选择格式和保存位置，确认后批量处理。文件在本机转换，不会自动上传。

![啥都转的深色主界面，左侧切换工具，中间添加文件，右侧选择输出设置](preview.png)

## 选择工具

| 想完成的任务 | 从哪里开始 |
| --- | --- |
| 视频换格式、改分辨率、预估输出大小 | 视频转换，支持 MP4、MKV、MOV、WebM、AVI |
| 从视频提取 MP3，或把录音转成其他格式 | 音频转换，支持 MP3、WAV、FLAC、M4A、AAC、OGG、Opus |
| 给照片缩小尺寸、批量改格式 | 图片转换，支持 JPG、PNG、WebP、BMP、TIFF |
| 把 Word、Excel、CSV 或多张照片合成 PDF | 文档转 PDF，可逐份转换，也可按顺序合并 |
| 转成 Word、Excel、图片，或合并、拆分、压缩 PDF | PDF 工具，可选页码和图片清晰度 |
| 从扫描件、照片中识别可编辑文字或表格 | 文字识别，支持中英文离线 OCR，输出 TXT、DOCX、XLSX |
| 将多个文件及文件夹一起打包，或解压 ZIP | ZIP 工具，支持未加密的 ZIP |

## 安装

适用于 Windows 10 / 11 x64，需要 .NET Framework 4.8 或更高版本。只需下载上方的 EXE，双击后选择安装位置。安装包内置转码、文档、图像和 OCR 组件，基础功能不需要另装 Office、Python、FFmpeg 或压缩软件。

安装程序未做代码签名。建议从本仓库的 [Releases](https://github.com/zzx-studio/YingZhuan/releases) 下载，安装前按[指南](GUIDE.md#校验安装包)核对 SHA-256。GitHub 自动生成的源码压缩包只含本仓库的说明和预览图。

安装新版会创建「啥都转」桌面快捷方式。它可与[映转 2.0](https://github.com/zzx-studio/YingZhuan/releases/tag/v2.0.0) 共存。旧版使用说明可查阅[映转 2.0 指南](https://github.com/zzx-studio/YingZhuan/blob/71a9aa82a0616fc33b582c029d5506af7ddcfdab/GUIDE.md)。

## 使用提示

- 原文件保持不变，同名结果自动编号。取消时默认丢弃本批所有暂存结果，也可以勾选保留已完成的项目。
- 视频大小为估算值。复杂文档会重新排版，OCR 生成的文字和表格请核对，尤其是日期、金额和编号。
- 本仓库提供免费安装包和使用说明，应用本身未开放源代码。独立调用的 FFmpeg 和 FFprobe 沿用 2.0 离线版的同一构建，按 GPLv3 分发。[FFmpeg 源码、构建脚本及依赖获取资料](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-FFmpeg-Sources.zip)与[第三方组件说明](GUIDE.md#第三方组件)可单独查阅。
