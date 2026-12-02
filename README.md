# VESPER

**S17AG · Windows x64 VST3 · 0.7.19**

**把总线和母带收尾放进同一个插件。** VESPER 适合已经有明确听感目标、想自己决定 EQ、压缩、染色和响度做到哪一步的制作人。可以只开一个模块，也可以串起整条处理链。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/vesper/releases/download/v0.7.19/VESPER-0.7.19-Windows-VST3.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/vesper/releases/download/v0.7.19/VESPER-0.7.19-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/vesper/releases/tag/v0.7.19)

![天穹：波形、削峰与限制的监视界面](ui-preview.png)

*天穹：波形、削峰与限制的监视界面*

## 0.7.19

- 顶栏 **Input** 调节进链电平，**Output** 调节整条处理链之后的最终电平。Output 在限制器之后，不会改变限制器的增益衰减；正增益可能令最终 True Peak 高过 Ceiling，导出前请看最终输出表。
- 双击 Input / Output、EQ 频率／增益／Q 的数字可直接输入；Enter 确认，Esc 取消。Pultec 的提升、衰减和带宽同样可以直接输入。
- EQ 增益推子与节点同步，支持的数字曲线可切换到 Q 32。优化分段独听提示，频段逐级混合保留统一入口。

## 主要功能

| 模块 | 用来做什么 |
| :--- | :--- |
| 母带 EQ | 数字滤波与硬件风格曲线，用于修频段或做整体音色塑形。 |
| 蚀镜 | 动态共振抑制，处理只在部分段落冒出来的刺耳窄峰。 |
| 六段动态 / 声场 | 分频控制动态和宽度；用分段独听和 Mid/Side 处理检查哪一块真的需要动。 |
| 天炉 / 星图混合 | 给不同频段不同的染色，在多种处理特性之间连续混合。 |
| 天穹 | 在软削峰和限制之间分摊峰值压力；用波形、增益衰减和 True Peak 看推响时保住了什么。 |

## 怎么选模块

| 你听到的情况 | 从哪里下手 |
| :--- | :--- |
| 整首偏暗，或者低中频整体太厚 | 先用母带 EQ 做宽幅、小幅调整。数字滤波适合精确校正；硬件风格曲线适合整体塑形。 |
| 某个尖峰只在某几个字或几下镲片跳出来 | 用蚀镜做动态共振抑制。先听刺耳感是否减少，再确认咬字和镲片尾音还在。 |
| 低音一进来，整首的其他部分也跟着缩 | 先独听对应频段，再试六段动态。尽量让控制落在问题频段，而不是把整条总线一起压下去。 |
| 想要更厚的质感，但不想整首都变暗 | 用天炉把染色集中在需要的频段。星图可连续混合不同特性；以等响对比判断是音色变化还是单纯更响。 |
| 想让主唱和贝斯保持居中，两侧稍微展开 | 在频段与声场中分别检查 Mid（左右共有成分）和 Side（左右差异）。把立体声合成单声道再听一次，确认核心声部没有变薄。 |

## 一条可复用的母带工作流

**校正频谱 → 整理动态与声场 → 选择性染色 → 控制输出峰值。** 这是排查和调音的顺序，不是内部信号路由图。问题不在某一段，就不用开对应模块。

天穹里的软削峰适合先接住短促的尖峰，限制器负责约束限幅级的输出；顶栏 Output 若再加正增益，最终峰值可能超过 Ceiling。推响时先听踢鼓的起音和低频的收尾：踢鼓变扁、低音拖尾或整首随拍子起伏，都比响度数字更能说明已经推过头。用波形、增益衰减和最终 True Peak 交叉检查，再用等响 A/B 确认。Delta 适合听改动集中在哪里，不用把差值当成成品音色来评价。

**总线和最终母带的用法不同。** 放在鼓组、乐器或混音总线上时，可以只用动态、染色或 EQ，把最后的输出峰值控制留给母带；做最终交付时，再用天穹处理成品峰值。

## 安装

关闭 DAW，解压插件 ZIP，把完整的 **`MasterConsole.vst3`**（宿主里显示为 VESPER）文件夹复制到 `C:\Program Files\Common Files\VST3`。在宿主的插件管理器里重新扫描。不要单独复制文件夹里的二进制。当前发布只提供 Windows x64 VST3。

## 快速上手

1. 把 VESPER 插在混音总线或母带链上。先留一点输入余量，只开这首歌需要的模块。
2. 先处理听得到的问题。用 EQ 或蚀镜修频段，再决定是否用分段压缩、染色和声场。
3. 最后用天穹推响。听鼓头和低频有没有变扁，留意 True Peak；用等响 A/B 和 Delta 核对差别。

## 常见问题

- **扫描不到？** 插件包名是 `MasterConsole.vst3`，宿主里显示为 VESPER。确认复制了完整的 VST3 包，并用支持 64 位 VST3 的宿主重新扫描。
- **这些是原厂设备吗？** 硬件风格曲线和染色是插件里的模拟处理。
- **下载哪个文件？** 想用插件选 Windows ZIP；想看代码、改代码或自己编译，选同版本的 `-source.zip`。

## 源码与构建

Windows x64，Visual Studio 2022 C++ 工具链和 CMake 3.21+。源码包内的 `README.md` 有完整编译和测试命令。请在 [Releases](https://github.com/s17anilamgemini-ai/vesper/releases/tag/v0.7.19) 的 Assets 里选择 **`VESPER-0.7.19-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A Windows x64 VST3 mastering and bus processor with EQ, resonance control, multiband dynamics and stereo processing, coloration, and peak limiting. Download the Windows build or the corresponding source archive using the links above.

In 0.7.19, the top-bar Output trim is a pure gain stage **after** the limiter. It does not change gain reduction; positive trim can exceed the limiter ceiling. Double-click the Input / Output or EQ numbers to enter values, then press Enter to apply or Esc to cancel.

### Getting started

Insert VESPER on a bus or on the mastering chain. Use the broad mastering EQ for overall balance, dynamic resonance control for intermittent peaks, and band solo to check where dynamics or stereo adjustments are needed. Use coloration selectively. At the output, listen for flattened transients or bass pumping while checking gain reduction and True Peak. Compare at matched loudness before committing. The VST3 bundle is named `MasterConsole.vst3` on disk and shown as VESPER in the host.
