# 啥都转 3.0.1 使用指南

[返回首页](README.md)　·　[离线安装包](https://github.com/zzx-studio/YingZhuan/releases/download/v3.0.1/ShaDouZhuan-3.0.1-Offline-Setup.exe)　·　[所有版本](https://github.com/zzx-studio/YingZhuan/releases)

## 安装与升级

Windows 10 / 11 x64 电脑需具备 .NET Framework 4.8 或更新版本。双击安装包，按提示选择目录。安装到当前用户目录一般不需要管理员权限。安装时同时需要目标目录和临时目录的可用空间，两者都在同一个磁盘时建议至少预留 1.3 GB。

已经安装「啥都转」的用户请先退出程序，再运行新版安装包。程序会识别已登记的安装位置。旧版「映转」使用独立目录和快捷方式，可单独卸载。卸载入口在 Windows 设置的「应用」中，也可以在开始菜单选择「卸载 啥都转」。请把自己的资料与转换成品保存在程序目录以外的位置。

## 校验安装包

此安装包未做代码签名。在下载目录打开 PowerShell，运行下列命令。

```powershell
Get-FileHash -LiteralPath '.\ShaDouZhuan-3.0.1-Offline-Setup.exe' -Algorithm SHA256
```

结果应与 [SHA256SUMS.txt](https://github.com/zzx-studio/YingZhuan/releases/download/v3.0.1/SHA256SUMS.txt) 及下列值相同，大小写不限。如果不一致，请停止安装并重新下载。

```text
784af76e1afc076fe9920732684c73f189c5e9d09b59b65ea152826db30c66d6
```

## 添加、保存与取消

1. 选择工具，把文件拖进窗口，或按 Ctrl + O 选择文件。程序会根据文件类型选择可用工具。各个工具的队列相互独立。
2. 在右侧选择参数。把视频转成音频时，选「音频转换」再添加视频。合并 PDF 时用上下箭头调整顺序。
3. 默认把结果存到各自原文件所在目录。合并和打包默认保存到第一项所在目录，也可以点底部的「更改」选择其他位置。
4. 按 Ctrl + Enter 或点右下角按钮，核对参数、文件数量与保存位置，确认后开始。转换结束后点文件夹图标查看结果。
5. 处理期间按 Esc 或点「取消任务」。确认取消会丢弃本批所有暂存结果。多文件逐份处理时，可勾选保留已完成的项目，正在处理的半成品会清理。取消不会删除原文件或以前批次的结果。

## 影音与图片

- **视频**　可用 MP4、MKV、MOV、WebM、AVI。支持保留分辨率或选择 360p 到 2160p 的预设、修改视频及音频码率。按画面比例换算实际尺寸。开始前的大小估算与最终文件可能有差异，尤其是短视频和可变码率内容。处理主画面与第一条音轨，额外音轨、章节和字幕请保留原件。
- **音频**　可选 MP3、WAV、FLAC、M4A、AAC、OGG、Opus。根据格式调整码率、采样率和声道。没有音轨的视频无法提取声音。转成无损格式不能找回原先已经丢失的细节。
- **图片**　可输出 JPG、PNG、WebP、BMP 和 TIFF。可设最大宽高或最长边，只等比缩小。JPG 和 BMP 将透明区域填为白色，多页图片与动图只取第一帧。

## 文档、PDF 和识别

- **文档转 PDF**　支持 DOCX、DOC、XLSX、XLS、CSV 与图片。选择逐份转换，或将队列合并为一个 PDF。内置排版适合普通正文和数据表，旧版 DOC 只提取正文。图表、字体、合并单元格、页眉页脚及分页可能有变化。表格优先显示缓存计算结果，缺少缓存时可能显示公式文本。
- **本机 Office 排版**　需要本机已经安装并激活 Microsoft Word 或 Excel。仅对可信文档使用。未安装 Office 时请选择内置排版。
- **PDF 工具**　可合并、拆分、压缩 PDF，也能转为图片、Word 或 Excel。页码留空处理全部页面，输入 `1,3-5` 可选第 1、3、4、5 页。拆分时每份页数填 2 会每两页生成一份。压缩不会保证文件变小，无法减小时保留原质量副本。请保留需要验证数字签名的原件。加密 PDF 请先使用有权访问的未加密副本。
- **文字识别**　扫描件、图片和 PDF 可转成可编辑的 TXT、DOCX 或 XLSX。自动模式优先读取 PDF 文字层，缺少文字的页面使用中英文 OCR。图文混排或文字层有误时，可改为「全部使用 OCR」。Excel 每页一个工作表，按文字位置分列，保留为文本，不能还原原始公式。复杂表格、倾斜扫描件和手写内容请人工复核。

## ZIP 压缩与解压

可以把文件及文件夹放入同一个压缩包，保存位置应在待打包文件夹以外。每个 ZIP 会解压到独立文件夹。旧版 ZIP 的中文文件名出现乱码时，可以切换编码后重试。仅支持未加密 ZIP，每个压缩包最多 10 万项，解压总量上限为 32 GB。程序会检查剩余空间并拒绝危险路径、符号链接或重复条目。

## 第三方组件

程序在本地以独立进程调用 FFmpeg 和 FFprobe，使用与映转 2.0 离线版相同的 64 位静态构建 `n9.1-60-g6e8d120833`，按 GPLv3 分发。参见 [FFmpeg 对应提交](https://github.com/FFmpeg/FFmpeg/commit/6e8d12083321657c87c12cb0312bc865005d3683)、[构建脚本快照](https://github.com/FFmpeg-Builds/FFmpeg-Builds/commit/a205323295fe2ab7b3b7c459c73cd5b025fdce48)和[第三方源码资料包](https://github.com/zzx-studio/YingZhuan/releases/download/v2.0.0/YingZhuan-2.0.0-FFmpeg-Sources.zip)。资料包含源码、构建脚本、补丁、依赖清单和获取说明，部分依赖按包内清单从上游获取。

中英文识别使用 [RapidOCR](https://github.com/RapidAI/RapidOCR) 与 [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 模型。此版适配了 OpenCV DNN 本机推理和矩形边界处理。随附的授权、修改说明与其他组件信息见安装目录下的 `docs`、`core` 和 `tools` 目录。应用本身未开放源代码。
