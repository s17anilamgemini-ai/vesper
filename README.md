# VESPER

**S17AG · Windows x64 VST3 · 0.7.19**

**把总线和母带收尾放进同一个插件。** VESPER 适合已经有明确听感目标、想自己决定 EQ、压缩、染色和响度做到哪一步的制作人。可以只开一个模块，也可以串起整条处理链。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/vesper/releases/download/v0.7.19%2Bsigned.1/VESPER-0.7.19-Windows-VST3.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/vesper/releases/download/v0.7.19%2Bsigned.1/VESPER-0.7.19-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/vesper/releases/tag/v0.7.19%2Bsigned.1)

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

## v0.7.19 信号路径

下面是代码中的湿声路径，不是面板从左到右的顺序。没有启用的模块保持相应旁通；为原有工程保留的内部控制不会因为 0.7.19 新增或改变顶栏调节而迁移。工程全局旁通与分段独听另走监听路径。

```text
宿主输入 → Input 增益 / 可选输入处理 → 机架
         → 经典处理，或干声 + A/B/C 并行处理差值
         → 夜鳞染色 → 旧版内部 Output 参数 → 收尾 EQ
         → 蚀镜动态共振控制 → [声场位置：前]
         → 母带音色 EQ → 星纹镜各 EQ 频段 → 六段动态 → [声场位置：后]
         → 输出变压器色彩 → 微声低频谐波 → 天穹驱动
         → 软削峰 → 可选去直流 → 限制器
         → 顶栏 Output 增益 → 最终输出表头 / 宿主
```

声场可以在 EQ／多段前或后选择，不是两级串联。这样可以决定到底是先整理 Mid/Side 的比例再进入 EQ 和动态，还是先把频谱和动态形状定下来再调整宽度。削峰在限制器前，限制器侧的波形和增益衰减反映该处理级；主输出响度、峰值与频谱则按顶栏 Output **之后**的节目声测量。

### 三路并行和四段逐级

A、B、C 不各自复制一份完整干声相加，而是把每一路相对本级输入的**处理差值**按权重加回同一份干声。简化地写，稳态输出为 `x + 总混合 × Σ(通道路由量 × [通道处理(x) - x])`。这样提高某一路时，叠加的是它改变的部分，而不是额外堆一份原信号。星图连续权重、通道力度和通道混入量是不同控制：力度进入所选电路的响应，混入量控制差值回到总线的程度。

在「四段逐级」中，名义分界为 **150 Hz / 850 Hz / 4.3 kHz**，每一段可独立选处理，再叠回本级输入。不要把它和六段母带动态或声场模块自己的分段混为一谈。Solo 是在听某段节奏、音色或声像问题的工具；检查后返回全频，不要只凭独听判断整个母带。

## DSP 与软件等效电路

以下均为**软件等效框图**。符号说明滤波、增益检测或合成关系，不是厂机内部接线、实物元件表或硬件复刻图。原厂风格名称只标识曲线或响应的设计方向。

### EQ：连续调谐，数字与硬件风格分开

数字 EQ 使用拓扑保持变换（TPT）的状态变量滤波结构。高通、带通、低通与直通分量用不同权重合成滤波响应；参数变化对内部系数进行过渡，而不是直接切换两套滤波器输出。最小相位与自然相位用于数字曲线；硬件风格曲线保持其各自响应，不共用这两个选项。Q 值越高，作用频带通常越窄；支持扩展的数字滤波器可从 Q 8 档切到 Q 32，硬件曲线不因此改变带宽。

```text
                               ┌─ 带通分量 ─┐
输入 ─┬─ 状态变量滤波器 ────────┤            ├─ 加权和 → 输出
      │                        └─ 低通分量 ─┤
      └─────────────────── 直通分量 ────────┘
               参数：中心频率 / 阻尼（与 Q 对应）/ 输出权重
```

Pultec 式低频由**独立的提升和衰减**曲线组合。提升在所选低频附近起作用；衰减肩部会从更高的位置开始，间距受带宽设置影响，因此两边一起转也不一定互相抵消。Manley 式宽带有宽窄与有效峰值联动；Baxandall 式高频架用两条一阶等效响应构成平滑过渡。API 550、1073 和 SSL G 样式同样是曲线解释，而不是包含输入输出阻抗、原机电源及全部非线性的电路模型。

```text
Pultec 式等效：IN → 低频提升曲线 → 位置不同的低频衰减曲线 → OUT
                            ↑                     ↑
                       独立提升量             独立衰减量
                    肩部间距由带宽设置改变
```

### 蚀镜、多段压缩和 Mid/Side

蚀镜在检测支路运行频域分析，寻找相对于附近频谱抬高的峰值；音频本身不穿过 FFT 缓冲，而是经过最多五个跟踪频率的最小相位钟形滤波级。频率、深度的更新会平滑过渡。对持续突出但不是共振的主音或希望保留的乐器泛音，仍需用输入／处理后监听核对，不要用过深的削减把它磨平。

六段动态有可调分频，检测、动态衰减和补偿按频带处理。VCA、光学、FET 和二极管桥代表不同的检测／响应包络模型，不是更换实体器件。立体声下，常用的等效矩阵是 `Mid = (L+R)/2`、`Side = (L−R)/2`，再用 `L = Mid+Side`、`R = Mid−Side` 合成。指定只处理某一域时，某些模块只把该域的变化量放回原声，未选中的成分不经过该非线性处理。

```text
       ┌─ 频段输入 → 电平检测 → 阈值 / 响应包络 ─┐
分频 ──┤                                        ↓
       └─ 频段输入 ───────────────→ 依包络调整增益 → 补偿 → 合成
```

### 天穹：削峰、限幅和最后的 Output 是三件事

软削峰只把连续软拐点生成的差值按比例混回，使用反导数差分降低非线性混叠，不对 True Peak 作承诺。True Peak 模式的限制级在旁路检测支路用三级 2× 插值估计采样点之间的峰值；带前瞻的立体声联动增益包络作用于延迟对齐的音频。Sample Peak 模式约束的是采样峰值，不等同于 True Peak。旁路某一级或调整最终 Output 都不应被当成新增一层保护。

```text
                    ┌─ 峰值检测 → 目标增益 → 包络平滑 ─┐
削峰后的信号 ──────┤                                    ↓
                    └─ 延迟对齐 ────────────────────── 乘法 ← 联动增益
                                                          ↓
                                            顶栏 Output → 最终电平表
```

顶栏 Output 单独乘一个平滑增益：`y = x限幅后 × 10^(Output dB/20)`。+3 dB 不会让限制器多压 3 dB；它仍会真实提高最终峰值，所以**最终 True Peak 可以超过 Ceiling，甚至超过 0 dBTP**。监听时请留足余量，导出前以成品输出表头核对，编码或重采样之后若有严格交付标准，再测最终文件。

## 操作示例

| 目标 | 实际操作 | 怎么确认没有过量 |
| :--- | :--- | :--- |
| 混音总线低中频堆积，但低音不应变薄 | 先用星纹镜宽钟形检查偏厚位置，双击频率和增益读数精调；如果问题只在部分段落出现，减小静态调整，试六段动态。 | 等响切换时检查底鼓和贝斯有没有同时失去重量。solo 只用于定位，然后回到全频。 |
| 主唱某几个字、镲片某一下冒尖 | 用蚀镜捕捉瞬发频点，观察频谱和 Delta。稳定、明显的窄峰才考虑高 Q 数字 EQ。 | 如果 Delta 大部分是连贯人声、持续镲片或旋律主体，退回一点，不要只追着频谱峰值削。 |
| 氛围想更宽，但不能牺牲单声道 | 音色定好后再选声场后置；只让需要的频段稍宽，保留中央低频。 | 看相关度，再听单声道；人声或低音忽然变薄就回退。 |
| 参考版更响，但你的鼓不能被压扁 | 用天穹驱动推到接近目标，先听削峰比例，再看限制器衰减和最后的 True Peak；需要单纯改变成品电平时才调顶栏 Output。 | 用等响 A/B 听开头与尾音，再核对最密段落和最强瞬态。输出增益不是额外响度保护。 |

### 使用边界

- **不代替人工判断。** 频谱峰不一定是坏音色；响度读数不是混音质量评分。Δ 表示处理差值，Solo 是定位监听，均不代表最终效果。
- **有缓冲与宿主差异。** 峰值前瞻和处理级对齐由插件与宿主延迟补偿配合；不能保证所有 DAW 的实时监控都零延迟。高采样率与多个实例会增加使用资源。
- **不要让宿主扫描两个版本。** v0.7.19 是 Windows x64 VST3 预发行版，通过独立原生宿主与 DSP 回归，未在 FL Studio 实测。早期 0.7.17／0.7.18 测试工程如果保存了非零顶栏 Output，更新后同一个数值会作用在限幅之后，请重新试听并校验峰值。
- **对应源码入口。** 路由见源码包的 `src/engine/Engine.cpp` 和 `ParallelReturns.h`；滤波与动态见 `src/dsp/AdvancedEq.h`、`AdvancedMb.h` 和 `Resonance.h`；削峰和计量见 `PushShareClipper.h` 与 `src/meter/MasteringMeter.cpp`。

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

Windows x64，Visual Studio 2022 C++ 工具链和 CMake 3.21+。源码包内的 `README.md` 有完整编译和测试命令。请在 [Releases](https://github.com/s17anilamgemini-ai/vesper/releases/tag/v0.7.19%2Bsigned.1) 的 Assets 里选择 **`VESPER-0.7.19-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A Windows x64 VST3 mastering and bus processor with EQ, resonance control, multiband dynamics and stereo processing, coloration, and peak limiting. Download the Windows build or the corresponding source archive using the links above.

In 0.7.19, the top-bar Output trim is a pure gain stage **after** the limiter. It does not change gain reduction; positive trim can exceed the limiter ceiling. Double-click the Input / Output or EQ numbers to enter values, then press Enter to apply or Esc to cancel.

### Signal flow

Input → rack and optional parallel returns → coloration → finishing EQ and resonance control → mastering EQ and multiband dynamics, with stereo field placed before or after this section → drive and soft clipping → optional DC removal → limiter → final Output trim and meters. The Chinese sections above include equivalent DSP diagrams and examples; they are not original hardware schematics.

### Getting started

Insert VESPER on a bus or on the mastering chain. Use the broad mastering EQ for overall balance, dynamic resonance control for intermittent peaks, and band solo to check where dynamics or stereo adjustments are needed. Use coloration selectively. At the output, listen for flattened transients or bass pumping while checking gain reduction and True Peak. Compare at matched loudness before committing. The VST3 bundle is named `MasterConsole.vst3` on disk and shown as VESPER in the host.
