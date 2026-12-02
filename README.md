# VESPER

**S17AG · Windows x64 VST3 · 0.7.16**

**把总线和母带收尾放进同一个插件。** VESPER 适合已经有明确听感目标、想自己决定 EQ、压缩、染色和响度做到哪一步的制作人。可以只开一个模块，也可以串起整条处理链。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/vesper/releases/download/v0.7.16/VESPER-0.7.16-Windows-VST3.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/vesper/releases/download/v0.7.16/VESPER-0.7.16-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/vesper/releases/tag/v0.7.16)

![天穹：波形、削峰与限制的监视界面](ui-preview.png)

*天穹：波形、削峰与限制的监视界面*

## 主要功能

| 模块 | 用来做什么 |
| :--- | :--- |
| 母带 EQ / 蚀镜 | 宽频校正、硬件风格曲线，以及针对刺耳窄峰的动态共振抑制。 |
| 六段动态 / 声场 | 分频控制动态和宽度；用分段独听和 Mid/Side 处理检查哪一块真的需要动。 |
| 天炉 / 星图混合 | 给不同频段不同的染色，在多种处理特性之间连续混合。 |
| 天穹 | 在软削峰和限制之间分摊峰值压力；用波形、增益衰减和 True Peak 看推响时保住了什么。 |

## 安装

关闭 DAW，解压插件 ZIP，把完整的 **`MasterConsole.vst3`**（宿主里显示为 VESPER） 文件夹复制到 `C:\Program Files\Common Files\VST3`。在宿主的插件管理器里重新扫描。不要单独复制文件夹里的二进制。当前发布只提供 Windows x64 VST3。

## 快速上手

1. 把 VESPER 插在混音总线或母带链上。先留一点输入余量，只开这首歌需要的模块。
2. 先处理听得到的问题。用 EQ 或蚀镜修频段，再决定是否用分段压缩、染色和声场。
3. 最后用天穹推响。听鼓头和低频有没有变扁，留意 True Peak；用等响 A/B 和 Delta 核对差别。

## 源码与构建

Windows x64，Visual Studio 2022 C++ 工具链和 CMake 3.21+。源码包内的 `README.md` 有完整编译和测试命令。 请在 [Releases](https://github.com/s17anilamgemini-ai/vesper/releases/tag/v0.7.16) 的 Assets 里选择 **`VESPER-0.7.16-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A Windows x64 VST3 mastering and bus processor with EQ, resonance control, multiband dynamics and stereo processing, coloration, and peak limiting. Download the Windows build or the corresponding source archive using the links above.
