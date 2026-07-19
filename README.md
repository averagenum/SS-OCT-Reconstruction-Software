# SS-OCT Reconstruction Software

> 本仓库仅提供官方二进制发布包和使用文档，不公开软件源代码。
>
> Source code is not publicly distributed. This repository provides official binary releases and documentation only.

## 软件简介

SS-OCT Reconstruction Software 面向特定的 SS-OCT / SS-FF-OCT 数据处理流程，用于扫频全场 OCT 图像序列重建和结果浏览。当前功能包括：

- OCT 体数据重建；
- XY、XZ、YZ 截面浏览；
- 交互式 A-scan 查看；
- 二维显示范围、colormap 和绘图背景调整；
- 重建结果、metadata 与重建参数保存；
- 已有重建结果重新加载；
- 当前视图及 A-scan 数据导出。

软件只针对当前支持的数据组织方式和参数体系设计，不声明兼容所有 OCT 系统。

## 当前版本

当前候选版本：**1.0.0-rc1**。

发布资产：`OCTReconstructionSoftware-v1.0.0-rc1-win64.zip`

SHA-256：`9bdee0a344e4c627503431477d1813052c98c29df3bee409fc62143442774c56`

请从 GitHub Releases 页面下载完整 ZIP 和 `SHA256SUMS.txt`，并在解压前完成校验。

## 系统要求

- Windows 10 或 Windows 11；
- 64 位操作系统；
- 无需单独安装 Python；
- 必须下载并完整解压整个 win64 ZIP，不能只取出其中的 EXE。

## 下载与启动

1. 打开本仓库的 GitHub Releases 页面。
2. 下载对应版本的完整 win64 ZIP。
3. 根据同一 Release 提供的 `SHA256SUMS.txt` 校验 ZIP。
4. 将 ZIP 完整解压到可写目录。
5. 运行 `OCTReconstructionSoftware.exe`。
6. 不要只复制或移动单独的 EXE；程序需要同目录中的运行组件。
7. 不要直接在 ZIP 压缩包内部运行程序。

详细步骤见 [用户指南](docs/USER_GUIDE.md)。

## 基础使用流程

打开原始数据 → 设置重建参数 → 开始重建 → 查看 XY/XZ/YZ → 查看 A-scan → 保存结果或导出视图 → 后续重新加载已保存结果。

## 主要功能

- 从按序排列的 TIFF、PNG 图像序列载入原始数据；
- 设置物理背景、DC 去除、窗函数、k-space 重采样和色散补偿等重建参数；
- 执行 FFT 深度重建并显示进度；
- 浏览三向截面并联动选择 A-scan 位置；
- 在线性幅值与 dB 显示之间切换，并调整显示范围；
- 调整 colormap 和深色/浅色绘图背景；
- 保存、载入重建配置；
- 保存完整结果，重新加载已有结果；
- 导出当前二维视图以及 A-scan CSV、原始线性幅值 NPY 和曲线 PNG。

## 输入与结果

- 原始输入：文件夹中的 `*.tif`、`*.tiff` 或 `*.png` 图像序列；同一序列应具有一致的尺寸和数据类型。
- `result.npy`：三维重建体，轴顺序为 `[depth, y, x]`。
- 数值语义：NPY 保存原始线性 FFT 幅值，不包含 dB 转换、colormap、显示范围、主题或渲染像素。
- `result.json`：与 NPY 同名的结果 metadata，记录版本、数组契约、标定和实际处理参数等信息。
- `result.params.json`：可选的可复用重建配置。
- 只有 NPY、缺少 JSON 的旧结果仍可浏览，但 metadata、标定和参数信息可能不完整。

用户应使用自己的实验系统和已知样品独立验证输入排列、参数、标定和输出结果。

## 日志与错误反馈

日志保存在当前用户可写的应用数据目录中。可在软件中选择 **帮助 → 打开日志目录** 定位日志，无需猜测绝对路径。

提交问题前请阅读日志并仅附上与问题有关、已脱敏的片段。

## 已知限制

- 仅针对当前支持的数据组织方式和参数体系；
- 参数和输出必须结合用户自己的实验系统进行验证；
- 取消请求会在当前安全计算阶段返回后生效，不能保证立刻中断正在执行的数组运算或文件读取；
- 不用于医疗诊断或其他安全关键用途；
- 源代码暂不公开；
- 不承诺适用于所有 OCT 设备。

更多说明见 [已知限制](docs/KNOWN_LIMITATIONS.md)。

## 问题反馈

请通过 GitHub Issues 联系，并使用仓库提供的 Bug 报告模板。

不要上传未公开实验数据、隐私数据、大型原始数据、包含私人路径的完整日志、密码、令牌、密钥或账号信息。

## 使用许可

本软件采用闭源二进制许可，不是开源软件。下载或使用前请阅读 [LICENSE.txt](LICENSE.txt)。第三方组件适用其各自的许可证，见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。

## 作者

averagenum

联系方式：通过 GitHub Issues 联系。
