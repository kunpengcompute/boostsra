# API参考

本文档介绍KDNN支持的算子列表及详细说明，适用于需要了解KDNN算子类型及其功能的开发者。

## KDNN算子说明

### 算子范围

KDNN支持的算子如**表 1**所示。

**表 1** KDNN支持的算子<a id="KDNN支持的算子"></a>

<a name="zh-cn_topic_0000001831166845_zh-cn_topic_0000001135499637_table2979mcpsimp"></a>

| 算子名称 | 算子说明 |
| --- | --- |
| Eltwise | 逐元素运算算子。 |
| Layer Normalization | 层归一化算子。 |
| Inner Product | 矩阵内积算子。 |
| Softmax | Softmax归一化算子。 |
| Sum | 求和算子。 |
| Matmul | 矩阵乘法算子。 |
| Convolution | 卷积算子。 |
| Deconvolution | 反卷积算子。 |
| Concat | 拼接算子。 |
| Resampling | 重采样算子。 |
| Shuffle | 数据混洗算子。 |
| Reorder | 数据重排算子。 |
| Pool | 池化算子。 |
| Batch Normalization（bnormal） | 批归一化算子。 |
| Local Response Normalization（lrn） | 局部响应归一化算子。 |
| Reduction | 归约算子。 |
| PReLU | 参数化修正线性单元算子。 |
| Binary | 二元张量算子。 |
| RNN | 循环神经网络算子。 |
| Group Normalization | 分组归一化算子。 |
| SparseGemm | 稀疏矩阵乘法算子。 |
| MultiHeadAttention | 多头注意力算子。 |

### 算子说明

#### Eltwise

##### 功能描述

**算子功能<a name="section125193763216"></a>**

对张量中的各元素执行相同的运算，包括abs、exp、log等。

**算子公式<a name="section18781135743213"></a>**

$$
\mathrm{dst}_{i_1,i_2,i_3}=\operatorname{Operation}\!\left(\mathrm{src}_{i_1,i_2,i_3}\right)
$$

Eltwise算子支持的Operation种类如**表 1**所示。

> **说明：**`*_DST`为使用前向输出计算梯度的反向算子。其中，`LOGISTIC_DST`对应Sigmoid前向输出。

**表 1** KDNN ActivationFunction算子及计算公式<a id="Operation种类"></a>

表中，`s`表示输入元素，`d`表示前向输出，`dd`表示`diff_dst`，`ds`表示`diff_src`；`alpha`和`beta`为构造函数参数。对于`*_DST`反向算子，`s`表示前向输出。

| 算子 | 方向 | 计算公式 |
| --- | --- | --- |
| ABS | Forward | $\displaystyle d=\lvert s\rvert$ |
| ABS | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,\operatorname{sign}(s),\quad\operatorname{sign}(0)=0$ |
| EXP | Forward | $\displaystyle d=e^s$ |
| EXP | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,e^s$ |
| EXP_DST | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,s$ |
| LINEAR | Forward | $\displaystyle d=\alpha s+\beta$ |
| LINEAR | Backward | $\displaystyle \mathrm{ds}=\alpha\,\mathrm{dd}$ |
| LOG | Forward | $\displaystyle d=\log s$ |
| LOG | Backward | $\displaystyle \mathrm{ds}=\frac{\mathrm{dd}}{s}$ |
| RELU | Forward | $\displaystyle d=\begin{cases}s&s>0\\\alpha s&s\le0\end{cases}$ |
| RELU | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&s>0\\\alpha\,\mathrm{dd}&s\le0\end{cases}$ |
| RELU_DST | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&s>0\\\alpha\,\mathrm{dd}&s\le0\end{cases}$ |
| ROUND | Forward | $\displaystyle d=\operatorname{nearbyint}(s)$，按当前浮点舍入模式取整；默认模式下恰好为半整数时取最近偶数。 |
| SQRT | Forward | $\displaystyle d=\sqrt{s}$ |
| SQRT | Backward | $\displaystyle \mathrm{ds}=\frac{\mathrm{dd}}{2\sqrt{s}}$ |
| SQRT_DST | Backward | $\displaystyle \mathrm{ds}=\frac{\mathrm{dd}}{2s}$ |
| SQUARE | Forward | $\displaystyle d=s^2$ |
| SQUARE | Backward | $\displaystyle \mathrm{ds}=2s\,\mathrm{dd}$ |
| TANH | Forward | $\displaystyle d=\tanh s$ |
| TANH | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\left(1-\tanh^2s\right)$ |
| TANH_DST | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\left(1-s^2\right)$ |
| SIGMOID | Forward | $\displaystyle d=\frac{1}{1+e^{-s}}$ |
| SIGMOID | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,d(1-d)$ |
| LOGISTIC_DST | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,s(1-s)$ |
| POW | Forward | $\displaystyle d=\alpha s^{\beta}$ |
| POW | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,\alpha\beta s^{\beta-1}$ |
| CLIP | Forward | $\displaystyle d=\min(\max(s,\alpha),\beta)$ |
| CLIP | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&\alpha<s\le\beta\\0&\text{otherwise}\end{cases}$ |
| CLIP_V2 | Forward | $\displaystyle d=\min(\max(s,\alpha),\beta)$ |
| CLIP_V2 | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&\alpha<s<\beta\\0&\text{otherwise}\end{cases}$ |
| CLIP_V2_DST | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&\alpha<s<\beta\\0&\text{otherwise}\end{cases}$ |
| HARDSIGMOID | Forward | $\displaystyle d=\min(\max(\alpha s+\beta,0),1)$ |
| HARDSIGMOID | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\alpha\,\mathrm{dd}&0<\alpha s+\beta<1\\0&\text{otherwise}\end{cases}$ |
| HARDSWISH | Forward | $\displaystyle d=s\min(\max(\alpha s+\beta,0),1)$ |
| HARDSWISH | Backward | $\displaystyle \mathrm{ds}=\begin{cases}0&\alpha s+\beta\le0\\\mathrm{dd}(2\alpha s+\beta)&0<\alpha s+\beta<1\\\mathrm{dd}&\alpha s+\beta\ge1\end{cases}$ |
| ELU | Forward | $\displaystyle d=\begin{cases}s&s>0\\\alpha(e^s-1)&s\le0\end{cases}$ |
| ELU | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&s>0\\\alpha e^s\,\mathrm{dd}&s\le0\end{cases}$ |
| ELU_DST | Backward | $\displaystyle \mathrm{ds}=\begin{cases}\mathrm{dd}&s>0\\(s+\alpha)\,\mathrm{dd}&s\le0\end{cases}$ |
| GELU_ERF | Forward | $\displaystyle d=\frac{s}{2}\left(1+\operatorname{erf}\frac{s}{\sqrt{2}}\right)$ |
| GELU_ERF | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\left[\frac{1}{2}\left(1+\operatorname{erf}\frac{s}{\sqrt{2}}\right)+\frac{s e^{-s^2/2}}{\sqrt{2\pi}}\right]$ |
| GELU_TANH | Forward | $\displaystyle u=\sqrt{\frac{2}{\pi}}(s+0.044715s^3),\quad d=\frac{s}{2}(1+\tanh u)$ |
| GELU_TANH | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\left[\frac{1+\tanh u}{2}+\frac{s}{2}(1-\tanh^2u)\sqrt{\frac{2}{\pi}}(1+0.134145s^2)\right]$ |
| SWISH | Forward | $\displaystyle d=s\,\operatorname{sigmoid}(\alpha s)$ |
| SWISH | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,\operatorname{sigmoid}(\alpha s)\left[1+\alpha s\left(1-\operatorname{sigmoid}(\alpha s)\right)\right]$ |
| SRELU | Forward | $\displaystyle d=\frac{\log(1+e^{\alpha s})}{\alpha}$ |
| SRELU | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\,\operatorname{sigmoid}(\alpha s)$ |
| MISH | Forward | $\displaystyle q=\log(1+e^s),\quad d=s\tanh q$ |
| MISH | Backward | $\displaystyle \mathrm{ds}=\mathrm{dd}\left[\tanh q+s\,\operatorname{sigmoid}(s)(1-\tanh^2q)\right]$ |

`ROUND`仅支持前向。`CLIP`与`CLIP_V2`的反向边界条件不同，具体见表中计算公式。

**表 2** 公式参数说明<a id="公式参数说明"></a>

<a name="table1694791217544"></a>

| 参数 | 参数说明 |
| --- | --- |
| s | src Tensor中的元素。 |
| d | dst Tensor中的元素。 |
| ds | diff_src Tensor中的元素。 |
| dd | diff_dst Tensor中的元素。 |
| α，β | 相应算子公式中的α，β入参，为常量浮点数。 |

##### 特性范围

**传播方向及数据类型<a name="section11288115412389"></a>**

前向输入支持`F32/F16/BF16`，`RELU`和`LINEAR`还支持`S32/S8/U8`。前向输入与输出的数据排布须一致，形状须匹配，输出缓冲区须能容纳全部输出元素。反向计算的`src`、`diff_dst`和`diff_src`须具有相同的TensorInfo，元素类型为`F32/F16/BF16`。

`CLIP/CLIP_V2/CLIP_V2_DST`要求`alpha<=beta`；`SRELU`前向要求`alpha!=0`；`ELU_DST/RELU_DST`反向要求`alpha>=0`。各算子的传播方向见`ActivationFunction`表。`ROUND`按当前浮点舍入模式取整，默认采用最近偶数舍入规则，与`std::round`的半整数规则不同。

**维度与数据排布<a name="section176701873395"></a>**

支持1维～5维 Tensor的顺序数据排布。

**表 3** Tensor维度对应参数数据排布<a id="Tensor维度对应参数数据排布"></a>

<a name="table14532145619237"></a>

| Tensor维度 | 输入src Tensor数据排布 | 输出dst Tensor数据排布 |
| --- | --- | --- |
| 1维 | dnnl_a | dnnl_a |
| 2维 | dnnl_ab | dnnl_ab |
| 3维 | dnnl_abc | dnnl_abc |
| 4维 | dnnl_abcd | dnnl_abcd |
| 5维 | dnnl_abcde | dnnl_abcde |

##### 使用示例

以下示例演示`RELU`的前向和反向计算。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo xInfo{Shape{1, 3}, F32::F32, Layout::AB};
    TensorInfo yInfo{Shape{1, 3}, F32::F32, Layout::AB};
    ActivationLayerFWD relu(xInfo, yInfo, ActivationFunction::RELU);
    float x[] = {-1.0f, 0.0f, 2.0f};
    float y[3]{};
    relu.Run(x, y);
    Print("y", y);
    return 0;
}
```

反向示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo xInfo{Shape{1, 3}, F32::F32, Layout::AB};
    float x[] = {-1.0f, 0.0f, 2.0f};
    TensorInfo diffSrcInfo{Shape{1, 3}, F32::F32, Layout::AB};
    TensorInfo diffDstInfo{Shape{1, 3}, F32::F32, Layout::AB};
    ActivationLayerBWD reluBwd(diffSrcInfo, diffDstInfo, xInfo, ActivationFunction::RELU);
    float diffDst[] = {1.0f, 1.0f, 1.0f};
    float diffSrc[3]{};
    reluBwd.Run(diffSrc, diffDst, x);
    Print("diffSrc", diffSrc);
    return 0;
}
```

`ActivationLayerBWD::Run`的第三个参数为前向输入`src`。使用`*_DST`算子时，传入对应的前向输出。

以下示例覆盖全部前向算法及对应的普通反向算法。反向输入梯度为`diff_dst=1`；`ROUND`采用最近偶数舍入模式。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    std::fesetround(FE_TONEAREST);
    struct ActivationCase {
        const char *name;
        ActivationFunction kind;
        float x, alpha, beta;
    };
    ActivationCase cases[] = {
        {"ABS", ActivationFunction::ABS, 2, 0, 0},
        {"EXP", ActivationFunction::EXP, 2, 0, 0},
        {"LINEAR", ActivationFunction::LINEAR, 2, 2, 1},
        {"LOG", ActivationFunction::LOG, 2, 0, 0},
        {"RELU", ActivationFunction::RELU, 2, 0.1f, 0},
        {"ROUND", ActivationFunction::ROUND, 2.5f, 0, 0},
        {"SQRT", ActivationFunction::SQRT, 4, 0, 0},
        {"SQUARE", ActivationFunction::SQUARE, 2, 0, 0},
        {"TANH", ActivationFunction::TANH, 2, 0, 0},
        {"SIGMOID", ActivationFunction::SIGMOID, 2, 0, 0},
        {"POW", ActivationFunction::POW, 2, 2, 3},
        {"CLIP", ActivationFunction::CLIP, 1, -1, 1},
        {"CLIP_V2", ActivationFunction::CLIP_V2, 1, -1, 1},
        {"HARDSIGMOID", ActivationFunction::HARDSIGMOID, 2, 0.2f, 0.5f},
        {"HARDSWISH", ActivationFunction::HARDSWISH, 2, 0.2f, 0.5f},
        {"ELU", ActivationFunction::ELU, -1, 1, 0},
        {"GELU_ERF", ActivationFunction::GELU_ERF, 2, 0, 0},
        {"GELU_TANH", ActivationFunction::GELU_TANH, 2, 0, 0},
        {"SWISH", ActivationFunction::SWISH, 2, 1, 0},
        {"SRELU", ActivationFunction::SRELU, 2, 1, 0},
        {"MISH", ActivationFunction::MISH, 2, 0, 0}
    };
    TensorInfo scalarInfo{Shape{1}, F32::F32, Layout::A};
    for (const auto &c : cases) {
        ActivationLayerFWD fwd(scalarInfo, scalarInfo, c.kind, c.alpha, c.beta);
        float y = 0, dd = 1, dx = 0;
        fwd.Run(&c.x, &y);
        std::cout << c.name << ".";
        Print("forward", &y, 1);
        if (c.kind != ActivationFunction::ROUND) {
            ActivationLayerBWD bwd(scalarInfo, scalarInfo, scalarInfo, c.kind, c.alpha, c.beta);
            bwd.Run(&dx, &dd, &c.x);
            std::cout << c.name << ".";
            Print("backward", &dx, 1);
        }
    }
    return 0;
}
```

`CLIP`和`CLIP_V2`示例取上界`x=beta`，用于展示两者的反向边界差异。

以下示例演示7种使用前向输出计算梯度的反向算子：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo scalarInfo{Shape{1}, F32::F32, Layout::A};
    struct DstActivationCase {
        const char *name;
        ActivationFunction kind;
        float dst, alpha, beta;
    };
    DstActivationCase dstCases[] = {
        {"EXP_DST", ActivationFunction::EXP_DST, std::exp(2.0f), 0, 0},
        {"LOGISTIC_DST", ActivationFunction::LOGISTIC_DST, 1.0f / (1.0f + std::exp(-2.0f)), 0, 0},
        {"TANH_DST", ActivationFunction::TANH_DST, std::tanh(2.0f), 0, 0},
        {"ELU_DST", ActivationFunction::ELU_DST, std::exp(-1.0f) - 1.0f, 1, 0},
        {"RELU_DST", ActivationFunction::RELU_DST, -0.2f, 0.1f, 0},
        {"SQRT_DST", ActivationFunction::SQRT_DST, 2, 0, 0},
        {"CLIP_V2_DST", ActivationFunction::CLIP_V2_DST, 1, -1, 1}
    };
    for (const auto &c : dstCases) {
        ActivationLayerBWD bwd(scalarInfo, scalarInfo, scalarInfo, c.kind, c.alpha, c.beta);
        float dd = 1, dx = 0;
        bwd.Run(&dx, &dd, &c.dst);
        Print(c.name, &dx, 1);
    }
    return 0;
}
```

#### Layer Normalization <a name="zh-cn_topic_0000002518231486"></a>

##### 功能描述

**算子功能<a name="section15421327113911"></a>**

层归一化算子。

**算子公式<a name="section36451039203911"></a>**

$\sigma^2$表示方差，对应API的`variance`缓冲区；$\varepsilon$对应`epsilon`。3维层归一化计算公式如下：

$$
\mathrm{dst}(t,n,c)=\gamma(c)\frac{\mathrm{src}(t,n,c)-\mu(t,n)}{\sqrt{\sigma^2(t,n)+\varepsilon}}+\beta(c)
$$

均值和方差支持运行时计算或外部输入。运行时计算公式如下：

$$
\mu(t,n)=\frac{1}{C}\sum_{c=0}^{C-1}\mathrm{src}(t,n,c)
$$

$$
\sigma^2(t,n)=\frac{1}{C}\sum_{c=0}^{C-1}\left(\mathrm{src}(t,n,c)-\mu(t,n)\right)^2
$$

设置`NormalizationFlags::RMS_NORM`时，不减去均值，最后一维元素的均方值保存在`variance`缓冲区中。计算公式如下：

$$
\begin{aligned}
\mathrm{mean\_square}(t,n)&=\frac{1}{C}\sum_{c=0}^{C-1}\mathrm{src}(t,n,c)^2,\\
\mathrm{dst}(t,n,c)&=\gamma(c)\frac{\mathrm{src}(t,n,c)}{\sqrt{\mathrm{mean\_square}(t,n)+\varepsilon}}+\beta(c).
\end{aligned}
$$

未启用`USE_SCALE`或`USE_SHIFT`时，分别使用`gamma=1`或`beta=0`。

**表 1** 公式参数说明<a id="公式参数说明_1"></a>

<a name="table153896413116"></a>

| 参数 | 描述 |
| --- | --- |
| $\gamma(c)$ | 缩放量。 |
| $\beta(c)$ | 偏移量。 |
| $\mu(t,n)$ | 平均值。 |
| $\sigma^2(t,n)$ | 方差，对应`variance`。 |
| $\varepsilon$ | 常数，用以提高数值稳定性。 |

##### 特性范围

**数据类型<a name="section167325623911"></a>**

**表 2** 参数数据类型<a id="参数数据类型"></a>

<a name="table1358756175219"></a>

| 输入src数据类型 | 输出dst数据类型 | 缩放量及偏移量数据类型 |
| --- | --- | --- |
| f32 | f32 | f32 |
| f16 | f16 | f16 |
| bf16 | bf16 | bf16 |

**传播方向及Flag支持<a name="section1497568406"></a>**

<a name="table1037018478586"></a>

| flag | 传播方向 |
| --- | --- |
| `NormalizationFlags::NONE` | 前向与反向；前向计算统计量，反向包含统计量对输入的梯度。 |
| `NormalizationFlags::USE_GLOBAL_STATS` | 前向与反向；使用调用方提供的固定统计量。 |
| `NormalizationFlags::USE_SCALE` | 前向与反向；启用scale，反向可输出diffScale。 |
| `NormalizationFlags::USE_SHIFT` | 前向与反向；启用shift，反向可输出diffShift。 |
| `NormalizationFlags::RMS_NORM` | 前向与反向；使用均方值归一化，可与scale/shift和固定统计量标志组合。 |

上述标志支持按位组合，LayerNorm前向不支持`FUSE_NORM_RELU`。`mean`和`variance`缓冲区使用F32；RMSNorm无需`mean`。

统计量Tensor的形状为输入Tensor去除末维后的形状。scale/shift的TensorInfo为一维，长度等于输入Tensor的末维长度。

**数据排布支持<a name="section6836517164016"></a>**

**表 3** Tensor维度对应参数数据排布<a id="Tensor维度对应参数数据排布_1"></a>

<a name="table76841024172615"></a>

| Tensor维度 | 输入src Tensor数据排布 | 输出dst Tensor数据排布 | 均值与方差Tensor数据排布 |
| --- | --- | --- | --- |
| 2维 | dnnl_ab | dnnl_ab | dnnl_a |
| 3维 | dnnl_abc | dnnl_abc | dnnl_ab |
| 4维 | dnnl_abcd | dnnl_abcd | dnnl_abc |
| 5维 | dnnl_abcde | dnnl_abcde | dnnl_abcd |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 4}, F32::F32, Layout::AB};
    TensorInfo statInfo{Shape{1}, F32::F32, Layout::A};
    TensorInfo scaleInfo{Shape{4}, F32::F32, Layout::A};
    NormalizationLayerFWD ln(srcInfo, statInfo, scaleInfo, srcInfo,
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float x[] = {1, 2, 3, 4};
    float scale[] = {1, 1, 1, 1};
    float shift[] = {0, 0, 0, 0};
    float y[4]{}, mean[1]{}, variance[1]{};
    ln.Run(x, y, scale, shift, mean, variance, true, 1.0e-5f);

    Print("mean", mean);
    Print("variance", variance);
    Print("y", y);
    return 0;
}
```

反向示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 4}, F32::F32, Layout::AB};
    TensorInfo statInfo{Shape{1}, F32::F32, Layout::A};
    TensorInfo scaleInfo{Shape{4}, F32::F32, Layout::A};
    NormalizationLayerFWD ln(srcInfo, statInfo, scaleInfo, srcInfo,
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float x[] = {1, 2, 3, 4};
    float scale[] = {1, 1, 1, 1};
    float shift[] = {0, 0, 0, 0};
    float y[4]{}, mean[1]{}, variance[1]{};
    ln.Run(x, y, scale, shift, mean, variance, true, 1.0e-5f);

    TensorInfo diffSrcInfo{Shape{1, 4}, F32::F32, Layout::AB};
    TensorInfo diffDstInfo{Shape{1, 4}, F32::F32, Layout::AB};
    TensorInfo diffScaleShiftInfo{Shape{4}, F32::F32, Layout::A};
    NormalizationLayerBWD lnBwd(srcInfo, statInfo, diffSrcInfo, diffDstInfo,
        scaleInfo, diffScaleShiftInfo,
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float diffDst[] = {1, 1, 1, 1};
    float diffSrc[4]{}, diffScale[4]{}, diffShift[4]{};
    lnBwd.Run(x, mean, variance, diffDst, scale, diffSrc, diffScale, diffShift, 1.0e-5f);
    Print("diffSrc", diffSrc);
    Print("diffScale", diffScale);
    Print("diffShift", diffShift);
    return 0;
}
```

反向计算使用前向保存的`mean`和`variance`。本例每个特征仅含一个样本，`diffScale[c]=diffDst[c]*(x[c]-mean)/sqrt(variance+epsilon)`。

RMSNorm示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 4}, F32::F32, Layout::AB};
    TensorInfo statInfo{Shape{1}, F32::F32, Layout::A};
    TensorInfo scaleInfo{Shape{4}, F32::F32, Layout::A};
    float x[] = {1, 2, 3, 4};
    float scale[] = {1, 1, 1, 1};
    NormalizationLayerFWD rms(srcInfo, statInfo, scaleInfo, srcInfo,
        NormalizationFlags::RMS_NORM | NormalizationFlags::USE_SCALE);
    float rmsDst[4]{}, meanSquare[1]{};
    rms.Run(x, rmsDst, scale, nullptr, nullptr, meanSquare, true, 1.0e-5f);

    Print("meanSquare", meanSquare);
    Print("rmsDst", rmsDst);
    return 0;
}
```

RMSNorm通过`variance`参数对应的缓冲区保存均方值。

#### Inner Product

##### 功能描述

**算子功能<a name="section6472163313418"></a>**

矩阵内积算子。

**算子公式<a name="section102471449419"></a>**

2维矩阵内积计算公式如下：

$$
\begin{aligned}\mathrm{dst}_{n,oc}={}&\alpha\sum_{i=0}^{ic-1}\mathrm{src}_{n,i}\,\mathrm{weights}_{oc,i}\\&+\beta\,\mathrm{dst}^{\mathrm{old}}_{n,oc}+\mathrm{bias}_{oc}\end{aligned}
$$

高维Tensor展平为2维 Tensor后计算。`bias`可为空，也可使用1维或2维形式广播到`M×N`输出。`Run`参数`alpha`和`beta`的默认值分别为1和0。

输入与权重Tensor的维度数须相同，除首维外的各维尺寸须一致；输出Tensor为2维。

**表 1** 公式参数说明<a id="公式参数说明_2"></a>

<a name="table874017480398"></a>

| 参数 | 参数说明 |
| --- | --- |
| n | 批次数。 |
| ic | 输入通道数。 |
| oc | 输出通道数。 |
| src | 源输入Tensor。 |
| weights | 权重Tensor。 |
| bias | 偏置Tensor。 |
| dst | 输出结果Tensor。 |

##### 特性范围

**传播方向<a name="section1069176124217"></a>**

<a name="table1726295173415"></a>

| 传播方向 | 具体类别 |
| --- | --- |
| Forward | dnnl_forward_training dnnl_forward_inference |
| Backward | dnnl_backward_data dnnl_backward_weights |

**数据类型<a name="section1827218164216"></a>**

**表 2** Forward传播方向对应的参数数据类型<a id="Forward传播方向对应的参数数据类型"></a>

<a name="table1663935671"></a>

| 输入src数据类型 | 权重weight数据类型 | 输出dst数据类型 | 偏置bias数据类型 |
| --- | --- | --- | --- |
| f32 | f32 | f32 | f32或无 |
| f16 | f16 | f16 | f16或无 |
| bf16 | bf16 | bf16 | bf16或无 |
| f16 | f16 | f32 | f32或无 |
| bf16 | bf16 | f32 | f32或无 |

**表 3** Backward（dnnl\_backward\_data类别）传播方向对应的参数数据类型<a id="Backward（dnnl\_backward\_data类别）传播方向对应的参数数据类型"></a>

<a name="table255719316915"></a>

| diff_src数据类型 | weight数据类型 | diff_dst数据类型 |
| --- | --- | --- |
| f32 | f32 | f32 |
| f16 | f16 | f16 |
| bf16 | bf16 | bf16 |
| f32 | f16 | f16 |
| f32 | bf16 | bf16 |

**表 4** Backward（dnnl\_backward\_weights类别）传播方向对应的参数数据类型<a id="Backward（dnnl\_backward\_weights类别）传播方向对应的参数数据类型"></a>

<a name="table1918318514109"></a>

| src数据类型 | diff_weight数据类型 | diff_dst数据类型 | diff_bias数据类型 |
| --- | --- | --- | --- |
| f32 | f32 | f32 | f32或无 |
| f16 | f16 | f16 | f16或无 |
| bf16 | bf16 | bf16 | bf16或无 |
| f16 | f32 | f16 | f32或无 |
| bf16 | f32 | bf16 | f32或无 |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo weiInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo dstInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo biasInfo{Shape{2}, F32::F32, Layout::A};
    InnerProductLayerFWD ip(srcInfo, weiInfo, dstInfo, biasInfo);
    float src[] = {1, 2};
    float wei[] = {3, 4, 5, 6}; // 两个输出通道，每个通道两个权重
    float bias[] = {1, -1};
    float dst[2]{};
    ip.Run(src, wei, dst, bias);

    Print("dst", dst);
    return 0;
}
```

本例对输入和各组权重求内积后加偏置，得到`[1*3+2*4+1, 1*5+2*6-1]`。

反向数据与权重计算示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo weiInfo{Shape{2, 2}, F32::F32, Layout::AB};
    float src[] = {1, 2};
    float wei[] = {3, 4, 5, 6};
    TensorInfo diffDstInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo diffSrcInfo{Shape{1, 2}, F32::F32, Layout::AB};
    InnerProductLayerBWDData ipBwdData(diffDstInfo, weiInfo, diffSrcInfo);
    float diffDst[] = {1, 2}, diffSrc[2]{};
    ipBwdData.Run(diffDst, wei, diffSrc);

    TensorInfo diffWeiInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo diffBiasInfo{Shape{2}, F32::F32, Layout::A};
    InnerProductLayerBWDWeights ipBwdWeights(diffDstInfo, srcInfo, diffWeiInfo, diffBiasInfo);
    float diffWei[4]{}, diffBias[2]{};
    ipBwdWeights.Run(diffDst, src, diffWei, diffBias);

    Print("diffSrc", diffSrc);
    Print("diffWei", diffWei);
    Print("diffBias", diffBias);
    return 0;
}
```

#### Softmax

##### 功能描述

**算子功能<a name="section11946533134215"></a>**

沿指定维度计算Softmax。`AlgorithmKind::LOGSOFTMAX`用于计算同一维度的对数Softmax。

输入与输出Tensor的形状须相同，计算维度由`axis`指定。

**算子公式<a name="section11971945184214"></a>**

$$
\mathrm{dst}_{ou,c,in}=\frac{\exp\!\left(\mathrm{src}_{ou,c,in}-\nu_{ou,in}\right)}{\sum_{ic}\exp\!\left(\mathrm{src}_{ou,ic,in}-\nu_{ou,in}\right)}
$$

其中，$\nu_{ou,in}=\max_{ic}\mathrm{src}_{ou,ic,in}$。使用`LOGSOFTMAX`时，输出为：

$$
\mathrm{dst}_{ou,c,in}=\mathrm{src}_{ou,c,in}-\nu_{ou,in}-\log\!\left[\sum_{ic}\exp\!\left(\mathrm{src}_{ou,ic,in}-\nu_{ou,in}\right)\right]
$$

**表 1** 公式参数说明<a id="公式参数说明_3"></a>

<a name="table874017480398"></a>

| 参数 | 参数说明 |
| --- | --- |
| src | 输入Tensor。 |
| dst | 输出Tensor。 |
| c | softmax运算所沿维度。 |
| `ou` | 最外维度。 |
| `in` | 最内维度。 |
| $\nu$（`nu`） | 数值稳定项，取归一化维度上元素的最大值：$\nu_{ou,in}=\max_{ic}\mathrm{src}_{ou,ic,in}$。 |

##### 特性范围

**传播方向<a name="section94017124310"></a>**

<a name="table1726295173415"></a>

| 传播方向 | 具体类别 |
| --- | --- |
| Forward | dnnl_forward_training dnnl_forward_inference |
| Backward | dnnl_backward_data |

**数据类型<a name="section11633511144316"></a>**

**表 2** 参数数据类型<a id="参数数据类型_1"></a>

<a name="table1358756175219"></a>

| 输入src数据类型 | 输出dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**维度与数据排布<a name="section4649428124313"></a>**

**表 3** Tensor维度对应参数数据排布<a id="Tensor维度对应参数数据排布_2"></a>

<a name="table76841024172615"></a>

| Tensor维度 | 输入src Tensor数据排布 | 输出dst Tensor数据排布 |
| --- | --- | --- |
| 1维 | dnnl_a | dnnl_a |
| 2维 | dnnl_ab | dnnl_ab |
| 3维 | dnnl_abc | dnnl_abc |
| 4维 | dnnl_abcd | dnnl_abcd |
| 5维 | dnnl_abcde | dnnl_abcde |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 3}, F32::F32, Layout::AB};
    SoftmaxLayerFWD softmax(info, info, 1, AlgorithmKind::SOFTMAX);
    float src[] = {0, 1, 2};
    float dst[3]{};
    softmax.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

输出元素之和约为1。计算对数概率时，使用`AlgorithmKind::LOGSOFTMAX`。

Softmax反向示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 3}, F32::F32, Layout::AB};
    SoftmaxLayerFWD softmax(info, info, 1, AlgorithmKind::SOFTMAX);
    float src[] = {0, 1, 2};
    float dst[3]{};
    softmax.Run(src, dst);

    TensorInfo diffDstInfo{Shape{1, 3}, F32::F32, Layout::AB};
    TensorInfo diffSrcInfo{Shape{1, 3}, F32::F32, Layout::AB};
    SoftmaxLayerBWD softmaxBwd(info, diffDstInfo, diffSrcInfo, 1, AlgorithmKind::SOFTMAX);
    float diffDst[] = {1, 0, 0}, diffSrc[3]{};
    softmaxBwd.Run(dst, diffDst, diffSrc);
    Print("diffSrc", diffSrc);
    return 0;
}
```

输入梯度之和约为0。

对数Softmax前向和反向使用相同的TensorInfo与`axis`；反向计算须传入前向对数输出。示例如下：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 3}, F32::F32, Layout::AB};
    float src[] = {0, 1, 2};
    SoftmaxLayerFWD logsoftmax(info, info, 1, AlgorithmKind::LOGSOFTMAX);
    SoftmaxLayerBWD logsoftmaxBwd(info, info, info, 1, AlgorithmKind::LOGSOFTMAX);
    float logDst[3]{}, logDiffSrc[3]{};
    float logDiffDst[] = {1, 0, 0};
    logsoftmax.Run(src, logDst);
    logsoftmaxBwd.Run(logDst, logDiffDst, logDiffSrc);

    Print("logDst", logDst);
    Print("logDiffSrc", logDiffSrc);
    return 0;
}
```

反向计算公式为$\mathrm{d}x_i=\mathrm{d}y_i-\exp(\mathrm{logDst}_i)\sum_j\mathrm{d}y_j$。

#### Sum

##### 功能描述

**算子功能<a name="section723948114314"></a>**

计算N个张量的加权和。

**算子公式<a name="section14477516144410"></a>**

$$
\mathrm{dst}(x)=\sum_{i=1}^{N}\mathrm{scale}_i\,\mathrm{src}_i(x)
$$

**表 1** 公式参数说明<a id="公式参数说明_4"></a>

<a name="table874017480398"></a>

| 参数 | 参数说明 |
| --- | --- |
| src | 输入src Tensor。 |
| dst | 输出dst Tensor。 |
| scales | 缩放系数。 |

##### 特性范围

**数据类型<a name="section26421029114411"></a>**

**表 2** 参数数据类型<a id="参数数据类型_2"></a>

<a name="table14307184310369"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**数据排布<a name="section1449134044414"></a>**

支持以下数据排布：

- 支持1维～5维 Tensor。
- N个输入Tensor与输出Tensor的形状须相同。对于支持的异构数据类型或排布组合，先转换为输出排布的F32数据，再求和并转换为输出类型。下表列出常用的相同排布组合。

**表 3** Tensor维度对应参数数据排布<a id="Tensor维度对应参数数据排布_3"></a>

<a name="table868914794012"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 1维 | dnnl_a | dnnl_a |
| 2维 | dnnl_ab | dnnl_ab |
| 3维 | dnnl_abc | dnnl_abc |
| 3维 | dnnl_acb | dnnl_acb |
| 4维 | dnnl_abcd | dnnl_abcd |
| 4维 | dnnl_acdb | dnnl_acdb |
| 5维 | dnnl_abcde | dnnl_abcde |
| 5维 | dnnl_acdeb | dnnl_acdeb |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 3}, F32::F32, Layout::AB};
    std::vector<TensorInfo> inputs{info, info};
    float scales[] = {1.0f, 0.5f};
    SumLayer sum(inputs, scales, info);
    float a[] = {1, 2, 3};
    float b[] = {2, 6, 8};
    const void *src[] = {a, b};
    float dst[3]{};
    sum.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

仅提供`SumLayer::Run`前向接口。反向传播由上层框架按各输入的`scale`计算并累加梯度。

#### Matmul

##### 功能描述

**算子功能<a name="section559511016456"></a>**

矩阵乘法算子。

**算子公式<a name="section1277182184518"></a>**

2维 Tensor：

$$
\begin{aligned}\mathrm{dst}_{m,n}={}&\alpha\sum_{k=0}^{K-1}\mathrm{src}_{m,k}\,\mathrm{weights}_{k,n}\\&+\beta\,\mathrm{dst}^{\mathrm{old}}_{m,n}+\mathrm{bias}_{m,n}\end{aligned}
$$

高维Tensor：

$$
\begin{aligned}\mathrm{dst}_{\mathbf b,m,n}={}&\alpha\sum_{k=0}^{K-1}\mathrm{src}_{\mathbf b_{\mathrm{src}},m,k}\,\mathrm{weights}_{\mathbf b_{\mathrm{weights}},k,n}\\&+\beta\,\mathrm{dst}^{\mathrm{old}}_{\mathbf b,m,n}+\mathrm{bias}_{\mathbf b_{\mathrm{bias}},m,n}\end{aligned}
$$

`src`、`weights`、`dst`和非空`bias`的维度数须相同。批次维度或偏置维度长度为1时支持广播，公式中的`b_src`、`b_weights`和`b_bias`在广播轴上取0。`bias`可省略，`alpha`和`beta`的默认值分别为1和0。

**表 1** 公式参数说明<a id="公式参数说明_5"></a>

<a name="table76401552018"></a>

| 参数 | 参数说明 |
| --- | --- |
| src | 源输入Tensor。 |
| weights | 权重Tensor。 |
| bias | 偏置Tensor。 |
| dst | 输出结果Tensor。 |
| m，n，k | 待计算矩阵A（m行，k列），矩阵B（k行，n列）和输出矩阵C（m行，n列）的行数和列数。 |

##### 特性范围

**数据类型<a name="section1022013433455"></a>**

**表 2** 参数数据类型<a id="参数数据类型_3"></a>

<a name="table18153134152317"></a>

| src数据类型 | weight数据类型 | dst数据类型 | bias数据类型 |
| --- | --- | --- | --- |
| f32 | f32 | f32 | f32 |
| f16 | f16 | f16 | f16 |
| bf16 | bf16 | bf16 | bf16 |
| f16 | f16 | f32 | f32/f16 |
| bf16 | bf16 | f32 | bf16/f32 |

**数据排布<a name="section1598135114456"></a>**

**表 3** Tensor维度对应参数数据排布<a id="Tensor维度对应参数数据排布_4"></a>

<a name="table14738119132511"></a>

| Tensor维度 | src数据排布 | weight数据排布 | dst数据排布 |
| --- | --- | --- | --- |
| 2维 | dnnl_ab/dnnl_ba | dnnl_ab/dnnl_ba | dnnl_ab/dnnl_ba |
| 3维 | dnnl_abc/dnnl_acb | dnnl_abc/dnnl_acb | dnnl_abc/dnnl_acb |
| 4维 | dnnl_abcd/dnnl_abdc | dnnl_abcd/dnnl_abdc | dnnl_abcd/dnnl_abdc |
| 5维 | dnnl_abcde/dnnl_abced | dnnl_abcde/dnnl_abced | dnnl_abcde/dnnl_abced |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo aInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo bInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo cInfo{Shape{2, 2}, F32::F32, Layout::AB};
    Gemm matmul(aInfo, bInfo, cInfo);
    float a[] = {1, 2, 3, 4};
    float b[] = {5, 6, 7, 8};
    float c[4]{};
    matmul.Run(a, b, c);

    Print("c", c);
    return 0;
}
```

批次维度长度为1时支持广播。启用偏置时，使用带`biasInfo`的构造函数。

`alpha`/`beta` 累加示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo aInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo bInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo cInfo{Shape{2, 2}, F32::F32, Layout::AB};
    Gemm matmul(aInfo, bInfo, cInfo);
    float a[] = {1, 2, 3, 4};
    float b[] = {5, 6, 7, 8};

    float cWithBeta[] = {1, 1, 1, 1};
    matmul.Run(a, b, cWithBeta, 2.0f, 0.5f);
    Print("cWithBeta", cWithBeta);
    return 0;
}
```

本例按`2 * (a*b) + 0.5 * cWithBeta_old`计算，其中`cWithBeta_old`为调用前的输出缓冲区内容。

##### 批次与偏置广播示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo batchAInfo{Shape{2, 1, 2}, F32::F32, Layout::ABC};
    TensorInfo batchBInfo{Shape{1, 2, 1}, F32::F32, Layout::ABC};
    TensorInfo batchCInfo{Shape{2, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo batchBiasInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    Gemm batchMatmul(batchAInfo, batchBInfo, batchCInfo, batchBiasInfo);
    float batchA[] = {1, 2, 3, 4}, batchB[] = {5, 6}, batchBias[] = {1};
    float batchC[2]{};
    batchMatmul.Run(batchA, batchB, batchC, batchBias);

    Print("batchC", batchC);
    return 0;
}
```

`batchC`的形状为`[2,1,1]`。两个批次共用B和偏置。B与A的维度数须相同，将2维 B用于3维 A时须补充长度为1的批次维度。

`Gemm`后处理仅支持单个SUM或RELU，不支持串联。使用SUM时，`Run::beta`须为0。RELU示例如下：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo aInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo bInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo cInfo{Shape{2, 2}, F32::F32, Layout::AB};
    float b[] = {5, 6, 7, 8};
    PostOps reluPostOp;
    reluPostOp.AppendEltwise(ActivationFunction::RELU);
    Attributes reluAttr;
    reluAttr.SetPostOps(reluPostOp);
    Gemm reluMatmul(aInfo, bInfo, cInfo, reluAttr);
    float negativeA[] = {-1, -2, 3, 4}, reluC[4]{};
    reluMatmul.Run(negativeA, b, reluC);

    Print("reluC", reluC);
    return 0;
}
```

#### Convolution

##### 功能描述

**算子功能<a name="section1123344184614"></a>**

卷积算子。

**算子公式<a name="section17199318134615"></a>**

2维卷积计算公式如下：

$$
\begin{aligned}
Y_{n,o,h_o,w_o}
&= b_o + \sum_{i,k_h,k_w} W_{o,i,k_h,k_w}\,X_{n,i,\eta_h,\eta_w}, \\
\eta_h &= h_o s_h-p_{h,l}+k_h(d_h+1), \\
\eta_w &= w_o s_w-p_{w,l}+k_w(d_w+1), \\
H_o &= \left\lfloor\frac{H_i+p_{h,l}+p_{h,r}-\bigl((K_h-1)(d_h+1)+1\bigr)}{s_h}\right\rfloor+1, \\
W_o &= \left\lfloor\frac{W_i+p_{w,l}+p_{w,r}-\bigl((K_w-1)(d_w+1)+1\bigr)}{s_w}\right\rfloor+1.
\end{aligned}
$$

求和仅包含输入有效范围内的元素，填充位置补零。

普通卷积的权重形状为`[OC, IC, spatial...]`。分组卷积增加最外侧分组维度，权重形状为`[G, OC/G, IC/G, spatial...]`；每个输出通道仅累加所属组的输入通道，输入和输出通道数均须能被`G`整除。`Shape`最多支持5维，显式分组权重适用于1维或2维空间卷积。

**表 1** 参数说明<a id="参数说明"></a>

<a name="table1956102174310"></a>

| 参数 | Depth | Height | Width | Comment |
| --- | --- | --- | --- | --- |
| Padding：Front，top and left | PDL | PHL | PWL | padding_l表示对应矢量的padding（l代表left）。 |
| Padding：Back，bottom and right | PDR | PHR | PWR | padding_r表示对应矢量的padding（r代表right）。 |
| Stride | SD | SH | SW | 跳转距离，在连续卷积时stride为1。 |
| Dilation | DD | DH | DW | 扩充值，无扩充时该值为0。 |
| src | - | - | - | 源输入Tensor。 |
| weights | - | - | - | 权重Tensor。 |
| bias | - | - | - | 偏置Tensor。 |
| dst | - | - | - | 输出结果Tensor。 |
| ic | - | - | - | 输入通道。 |
| oc | - | - | - | 输出通道。 |
| oh | - | - | - | 输出高度。 |
| ow | - | - | - | 输出宽度。 |
| kw | - | - | - | 卷积核宽度。 |
| kh | - | - | - | 卷积核高度。 |

##### 特性范围

**传播方向及数据类型<a name="section178171731134613"></a>**

常见浮点数据类型组合见下表。前向JIT路径还支持`S8:S8 -> S8/U8/S32/F32`和`U8:S8 -> S8/U8/S32/F32`整数类型组合，具体支持范围受`ValidateInput`和目标处理器指令集约束。

**表 2** Forward传播方向对应的参数数据类型<a id="Forward传播方向对应的参数数据类型_1"></a>

<a name="table18195141313124"></a>

| 传播方向 | src数据类型 | weight数据类型 | dst数据类型 | bias数据类型 |
| --- | --- | --- | --- | --- |
| dnnl_forward_training dnnl_forward_inference | f32 | f32 | f32 | f32 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f16 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | bf16 | bf16 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f32 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | f32 | bf16 |

**表 3** Backward（dnnl\_backward\_data类型）传播方向对应的参数数据类型<a id="Backward（dnnl\_backward\_data类型）传播方向对应的参数数据类型"></a>

<a name="table4183181815130"></a>

| 传播方向 | diff_src数据类型 | weight数据类型 | diff_dst数据类型 |
| --- | --- | --- | --- |
| dnnl_backward_data | f32 | f32 | f32 |
| dnnl_backward_data | f16 | f16 | f16 |
| dnnl_backward_data | bf16 | bf16 | bf16 |
| dnnl_backward_data | f32 | f16 | f16 |
| dnnl_backward_data | f32 | bf16 | bf16 |

**表 4** Backward（dnnl\_backward\_weights类型）传播方向对应的参数数据类型<a id="Backward（dnnl\_backward\_weights类型）传播方向对应的参数数据类型"></a>

<a name="table394771041417"></a>

| 传播方向 | src数据类型 | diff_weight数据类型 | diff_dst数据类型 | diff_bias数据类型 |
| --- | --- | --- | --- | --- |
| dnnl_backward_weights | f32 | f32 | f32 | f32 |
| dnnl_backward_weights | f16 | f16 | f16 | f16 |
| dnnl_backward_weights | bf16 | bf16 | bf16 | bf16 |
| dnnl_backward_weights | f16 | f32 | f16 | f16 |
| dnnl_backward_weights | bf16 | f32 | bf16 | bf16 |

**数据排布<a name="section741514919466"></a>**

支持1维、2维和3维空间卷积，分别对应3维、4维和5维 Tensor。`src`、`weights`和`dst`支持的数据排布组合如下：

<a name="table14121197159"></a>

| Tensor维度 | src数据排布 | weights数据排布 | dst数据排布 |
| --- | --- | --- | --- |
| 3维 | abc | abc | abc |
| 4维 | dnnl_abcd | dnnl_abcd | dnnl_abcd |
| 5维 | abcde | abcde | abcde |

**参数约束<a name="section3985027470"></a>**

<a name="table67011851162017"></a>

| 传播方向 | 变量名称 | 变量解释 | 变量约束 | 约束关系 |
| --- | --- | --- | --- | --- |
| dnnl_forward_training dnnl_forward_inference | mb | batch | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | ic | input channel | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | ih | input height | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | iw | input width | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | oc | output channel | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | kh | kernel height | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | kw | kernel width | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | oh | output height | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | ow | output width | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | sh | height-wise stride | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | sw | width-wise stride | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | dh | height-wise dilation | >=0 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | dw | width-wise dilation | >=0 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | ph | height padding | >=0 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | pw | width padding | >=0 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_forward_training dnnl_forward_inference | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | mb | batch | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | ic | input channel | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | ih | input height | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | iw | input width | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | oc | output channel | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | kh | kernel height | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | kw | kernel width | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | oh | output height | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | ow | output width | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | sh | height-wise stride | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | sw | width-wise stride | >=1 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | dh | height-wise dilation | >=0 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | dw | width-wise dilation | >=0 | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_data | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | oh，ow可以缺省，由benchdnn自动推导，也可以由用户设置，但需满足以下关系： `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1` 其中，[]表示向下取整。 |
| dnnl_backward_weights | mb | batch | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | ic | input channel | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | ih | input height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | iw | input width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | oc | output channel | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | kh | kernel height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | kw | kernel width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | oh | output height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | ow | output width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | sh | height-wise stride | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | sw | width-wise stride | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | dh | height-wise dilation | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | dw | width-wise dilation | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | ph | height padding | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | pw | width padding | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| dnnl_backward_weights | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo weiInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    TensorInfo dstInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo biasInfo{Shape{1}, F32::F32, Layout::A};
    ConvolutionLayerFWD conv(srcInfo, weiInfo, dstInfo, biasInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, ConvolutionAlgorithm::DIRECT);
    float src[] = {1, 2, 3, 4}, wei[] = {2}, bias[] = {1}, dst[4]{};
    conv.Run(src, wei, dst, bias);

    Print("dst", dst);
    return 0;
}
```

计算输出空间尺寸时，有效卷积核大小为`1+(k-1)*(dilation+1)`。`dilation=0`表示无膨胀。

##### 反向数据与权重示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo weiInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    TensorInfo biasInfo{Shape{1}, F32::F32, Layout::A};
    float src[] = {1, 2, 3, 4}, wei[] = {2};
    TensorInfo diffDstInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo diffSrcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo diffWeiInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    ConvolutionLayerBWDData bwdData(diffDstInfo, weiInfo, diffSrcInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, ConvolutionAlgorithm::DIRECT);
    ConvolutionLayerBWDWeights bwdWeights(diffDstInfo, srcInfo, diffWeiInfo, biasInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, ConvolutionAlgorithm::DIRECT);
    float diffDst[] = {1, 1, 1, 1}, diffSrc[4]{}, diffWei[1]{}, diffBias[1]{};
    bwdData.Run(diffDst, wei, diffSrc);
    bwdWeights.Run(diffDst, src, diffWei, diffBias);

    Print("diffSrc", diffSrc);
    Print("diffWei", diffWei);
    Print("diffBias", diffBias);
    return 0;
}
```

本例采用1×1卷积核，步幅为1，无填充，分别计算输入、权重和偏置梯度。

##### stride、padding、dilation与分组示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo biasInfo{Shape{1}, F32::F32, Layout::A};
    TensorInfo dilatedSrcInfo{Shape{1, 1, 5}, F32::F32, Layout::ABC};
    TensorInfo dilatedWeiInfo{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    TensorInfo dilatedDstInfo{Shape{1, 1, 3}, F32::F32, Layout::ABC};
    ConvolutionLayerFWD dilatedConv(dilatedSrcInfo, dilatedWeiInfo, dilatedDstInfo, biasInfo,
        Shape{2}, Shape{1}, Shape{1}, Shape{1}, ConvolutionAlgorithm::DIRECT);
    float dilatedSrc[] = {1, 2, 3, 4, 5}, dilatedWei[] = {1, 1};
    float zeroBias[] = {0}, dilatedDst[3]{};
    dilatedConv.Run(dilatedSrc, dilatedWei, dilatedDst, zeroBias);

    TensorInfo groupSrcInfo{Shape{1, 2, 1, 1}, F32::F32, Layout::ABCD};
    TensorInfo groupWeiInfo{Shape{2, 1, 1, 1, 1}, F32::F32, Layout::ABCDE};
    TensorInfo groupBiasInfo{Shape{2}, F32::F32, Layout::A};
    ConvolutionLayerFWD groupConv(groupSrcInfo, groupWeiInfo, groupSrcInfo, groupBiasInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, ConvolutionAlgorithm::DIRECT);
    float groupSrc[] = {3, 5}, groupWei[] = {2, 4}, groupBias[] = {0, 0}, groupDst[2]{};
    groupConv.Run(groupSrc, groupWei, groupDst, groupBias);

    Print("dilatedDst", dilatedDst);
    Print("groupDst", groupDst);
    return 0;
}
```

膨胀卷积的有效卷积核宽度为3，步幅为2，左右各填充1。分组卷积的两个分组分别计算`3*2`和`5*4`。

#### Deconvolution

##### 功能描述

**算子功能<a name="section137813644720"></a>**

反卷积算子，支持前向和反向计算。

**算子公式<a name="section_deconvolution_formula"></a>**

反卷积将各输入元素对输出的贡献累加，计算公式如下：

$$
Y_{n,o,h_o,w_o}
= b_o + \sum_{\substack{i,h_i,w_i,k_h,k_w \\ h_o=h_i s_h-p_{h,l}+k_h(d_h+1) \\ w_o=w_i s_w-p_{w,l}+k_w(d_w+1)}}
X_{n,i,h_i,w_i}\,W_{o,i,k_h,k_w}.
$$

求和仅包含映射到有效输出位置的元素，填充区域不参与计算。

输出尺寸为：

$$
H_o = (H_i-1)s_h + (K_h-1)(d_h+1) - p_{h,l} - p_{h,r} + 1.
$$

$$
W_o = (W_i-1)s_w + (K_w-1)(d_w+1) - p_{w,l} - p_{w,r} + 1.
$$

`dilation=0`表示无膨胀。

普通反卷积的权重形状为`[OC, IC, spatial...]`；分组反卷积的权重形状为`[G, OC/G, IC/G, spatial...]`，输入和输出通道数均须能被`G`整除。`Shape`最多支持5维，分组反卷积权重适用于1维或2维空间反卷积。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

常见浮点数据类型组合见下表。前向整数路径还支持`S8:S8 -> S8/U8/S32/F32`和`U8:S8 -> S8/U8/S32/F32`类型组合，具体支持范围受`ValidateInput`和目标处理器指令集约束。

**表 1** Forward传播方向对应的参数数据类型<a id="Forward传播方向对应的参数数据类型_2"></a>

<a name="table1614610477371"></a>

| 传播方向 | src数据类型 | weight数据类型 | dst数据类型 | bias数据类型 |
| --- | --- | --- | --- | --- |
| dnnl_forward_training dnnl_forward_inference | f32 | f32 | f32 | f32 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f16 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | bf16 | bf16 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f32 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | f32 | bf16 |

**表 2** Backward（dnnl\_backward\_data类型）传播方向对应的参数数据类型<a id="Backward（dnnl\_backward\_data类型）传播方向对应的参数数据类型_1"></a>

<a name="table16321114123915"></a>

| 传播方向 | diff_src数据类型 | weight数据类型 | diff_dst数据类型 |
| --- | --- | --- | --- |
| dnnl_backward_data | f32 | f32 | f32 |
| dnnl_backward_data | f16 | f16 | f16 |
| dnnl_backward_data | bf16 | bf16 | bf16 |
| dnnl_backward_data | f32 | f16 | f16 |
| dnnl_backward_data | f32 | bf16 | bf16 |

**表 3** Backward（dnnl\_backward\_weights类型）传播方向对应的参数数据类型<a id="Backward（dnnl\_backward\_weights类型）传播方向对应的参数数据类型_1"></a>

<a name="table111942116402"></a>

| 传播方向 | src数据类型 | diff_weight数据类型 | diff_dst数据类型 | diff_bias数据类型 |
| --- | --- | --- | --- | --- |
| dnnl_backward_weights | f32 | f32 | f32 | f32 |
| dnnl_backward_weights | f16 | f16 | f16 | f16 |
| dnnl_backward_weights | bf16 | bf16 | bf16 | bf16 |
| dnnl_backward_weights | f16 | f32 | f16 | f16 |
| dnnl_backward_weights | bf16 | f32 | bf16 | bf16 |

**数据排布<a name="section93424011482"></a>**

支持1维、2维和3维空间反卷积，分别对应3维、4维和5维 Tensor。`src`、`weights`和`dst`支持的数据排布组合如下：

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | weights数据排布 | dst数据排布 |
| --- | --- | --- | --- |
| 3维 Tensor | abc | abc | abc |
| 4维 Tensor | abcd | abcd | abcd |
| 5维 Tensor | abcde | abcde | abcde |

**参数约束<a name="section48721810144817"></a>**

<a name="table97546108427"></a>

| 传播方向 | 变量名称 | 变量解释 | 变量约束 | 约束关系 |
| --- | --- | --- | --- | --- |
| FWD_B、FWD_D、FWD_I | mb | batch | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | ic | input channel | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | ih | input height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | iw | input width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | oc | output channel | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | kh | kernel height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | kw | kernel width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | oh | output height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | ow | output width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | sh | height-wise stride | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | sw | width-wise stride | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | dh | height-wise dilation | >=0 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | dw | width-wise dilation | >=0 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B、FWD_D、FWD_I | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | mb | batch | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | ic | input channel | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | ih | input height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | iw | input width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | oc | output channel | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | kh | kernel height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | kw | kernel width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | oh | output height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | ow | output width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | sh | height-wise stride | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | sw | width-wise stride | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | dh | height-wise dilation | >=0 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | dw | width-wise dilation | >=0 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_D | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| BWD_W、BWD_WB | mb | batch | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | ic | input channel | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | ih | input height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | iw | input width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | oc | output channel | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | kh | kernel height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | kw | kernel width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | oh | output height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | ow | output width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | sh | height-wise stride | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | sw | width-wise stride | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | dh | height-wise dilation | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | dw | width-wise dilation | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W、BWD_WB | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo weiInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    TensorInfo dstInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo biasInfo{Shape{1}, F32::F32, Layout::A};
    DeconvolutionLayerFWD deconv(srcInfo, weiInfo, dstInfo, biasInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, DeconvolutionAlgorithm::DIRECT);
    float src[] = {1, 2, 3, 4}, wei[] = {2}, bias[] = {1}, dst[4]{};
    deconv.Run(src, wei, dst, bias);

    Print("dst", dst);
    return 0;
}
```

卷积核或步幅大于1时，按前述公式确定输出尺寸，并累加重叠位置的贡献。

##### 反向数据与权重示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo weiInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    TensorInfo biasInfo{Shape{1}, F32::F32, Layout::A};
    float src[] = {1, 2, 3, 4}, wei[] = {2};
    TensorInfo diffDstInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo diffSrcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo diffWeiInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    DeconvolutionLayerBWDData bwdData(diffDstInfo, weiInfo, diffSrcInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, DeconvolutionAlgorithm::DIRECT);
    DeconvolutionLayerBWDWeights bwdWeights(diffDstInfo, srcInfo, diffWeiInfo, biasInfo,
        Shape{1, 1}, Shape{0, 0}, Shape{0, 0}, DeconvolutionAlgorithm::DIRECT);
    float diffDst[] = {1, 1, 1, 1}, diffSrc[4]{}, diffWei[1]{}, diffBias[1]{};
    bwdData.Run(diffDst, wei, diffSrc);
    bwdWeights.Run(diffDst, src, diffWei, diffBias);

    Print("diffSrc", diffSrc);
    Print("diffWei", diffWei);
    Print("diffBias", diffBias);
    return 0;
}
```

本例的1×1反卷积无重叠位置，梯度对应前向的标量乘法。

##### 重叠累加示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo biasInfo{Shape{1}, F32::F32, Layout::A};
    TensorInfo overlapSrcInfo{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    TensorInfo overlapWeiInfo{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    TensorInfo overlapDstInfo{Shape{1, 1, 3}, F32::F32, Layout::ABC};
    DeconvolutionLayerFWD overlapDeconv(overlapSrcInfo, overlapWeiInfo, overlapDstInfo, biasInfo,
        Shape{1}, Shape{0}, Shape{0}, DeconvolutionAlgorithm::DIRECT);
    float overlapSrc[] = {1, 2}, overlapWei[] = {1, 1}, overlapBias[] = {0};
    float overlapDst[3]{};
    overlapDeconv.Run(overlapSrc, overlapWei, overlapDst, overlapBias);

    Print("overlapDst", overlapDst);
    return 0;
}
```

中间位置累加两个输入的贡献，输出宽度为`(2-1)*1+2=3`。

#### Concat

##### 功能描述

**算子功能<a name="section137813644720"></a>**

沿指定维度concat\_dimension（记为C）拼接N个输入Tensor。

**算子公式<a name="section986511368520"></a>**

$$
\mathrm{dst}(ou,c,in) = \operatorname{convert}\!\left(\mathrm{src}_i(ou,c^{\prime},in)\right).
$$

其中：

$$
\mathrm{offset}_i = \sum_{j<i} C_j, \qquad c = \mathrm{offset}_i+c^{\prime}.
$$

输入Tensor的非拼接轴尺寸必须一致。`convert`表示按支持的数据类型组合将输入元素转换为输出类型。

**表 1** 公式参数说明<a id="公式参数说明_6"></a>

<a name="table76401552018"></a>

| 参数 | 参数说明 |
| --- | --- |
| src | 源输入Tensor。 |
| dst | 目标Tensor。 |
| ou | 最外层维度。 |
| in | 最内层维度。 |
| c | 待拼接的维度。 |

Concat不区分前向和反向传播。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 2** 支持的数据类型组合<a id="支持的数据类型组合"></a>

支持的数据类型组合如下。输入元素可按支持的组合转换为输出类型。

<a name="table1614610477371"></a>

| src1数据类型 | src2数据类型 | ... | srcN数据类型 | dst数据类型 |
| --- | --- | --- | --- | --- |
| f32 | f32 | f32 | f32 | f32 |
| f16 | f16 | f16 | f16 | f16 |
| bf16 | bf16 | bf16 | bf16 | bf16 |
| s32 | s32 | s32 | s32 | s32 |
| s8 | s8 | s8 | s8 | s8 |
| u8 | u8 | u8 | u8 | u8 |

**数据排布<a name="section93424011482"></a>**

最高支持5维 Tensor。所有输入Tensor的维度数相同，非拼接轴尺寸一致，拼接轴尺寸可不同。输入输出数据排布须满足支持的组合。

<a name="table632335215406"></a>

| Tensor维度 | src1 / … / srcn / dst |
| --- | --- |
| 1维 Tensor | a |
| 2维 Tensor | ab、ba |
| 3维 Tensor | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

**参数约束<a name="section48721810144817"></a>**

<a name="table155981927194219"></a>

| 字段 | 含义 | 取值范围 |
| --- | --- | --- |
| --sdt | src数据类型。 | f32 f16 bf16 s32 s8 u8 |
| --ddt | dst数据类型。 | f32 f16 bf16 s32 s8 u8 |
| --stag | src数据排布。 | a ab ba abc acb bac bca cab cba abcd abdc acbd acdb adbc adcb bacd bcda cdab cdba dcab abcde abced abdec acbde acdeb adecb bacde bcdea cdeab cdeba decab |
| --dtag | dst数据排布。 | a ab ba abc acb bac bca cab cba abcd abdc acbd acdb adbc adcb bacd bcda cdab cdba dcab abcde abced abdec acbde acdeb adecb bacde bcdea cdeab cdeba decab |
| --axis | 拼接轴。 | [0, dim_num - 1] |
| [problem dim] | src0和src1的形状。 | N1xN11xN3xN4xN5: N1xN12xN3xN4xN5；非拼接轴尺寸必须一致。 |

>![icon-note](public_sys-resources/icon-note.gif) **说明：**
> 所有输入Tensor的数据类型必须相同。输入输出的数据类型和数据排布组合受`ValidateInput`及重排路径约束，非拼接轴尺寸必须一致。

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo aInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo bInfo{Shape{1, 1}, F32::F32, Layout::AB};
    TensorInfo outInfo{Shape{1, 3}, F32::F32, Layout::AB};
    ConcatLayer concat({aInfo, bInfo}, 1, outInfo);
    float a[] = {1, 2}, b[] = {3}, out[3]{};
    const void *src[] = {a, b};
    concat.Run(src, out);

    Print("out", out);
    return 0;
}
```

#### Resampling

##### 功能描述

**算子功能<a name="section137813644720"></a>**

对输入Tensor进行缩放，支持最近邻（nearest neighbor）和线性（linear）插值。

**算子公式<a name="section785918461612"></a>**

各空间轴的输出坐标y映射到输入连续坐标：

$$
u(y) = \left(y+\frac{1}{2}\right)\frac{I_{\mathrm{in}}}{I_{\mathrm{out}}}-\frac{1}{2}.
$$

最近邻插值：

$$
i(y) = \operatorname{clip}\!\left(\operatorname{round}(u(y)),0,I_{\mathrm{in}}-1\right), \qquad Y_y = X_{i(y)}.
$$

线性插值：

$$
\begin{aligned}
i_0 &= \operatorname{clip}\!\left(\lfloor u\rfloor,0,I_{\mathrm{in}}-1\right), \\
i_1 &= \operatorname{clip}\!\left(\lceil u\rceil,0,I_{\mathrm{in}}-1\right), \\
w_1 &= \lvert u-i_0\rvert, \qquad w_0=1-w_1.
\end{aligned}
$$

$$
Y_y = w_0 X_{i_0}+w_1 X_{i_1}.
$$

支持1维、2维、3维空间重采样，分别对应3维、4维、5维 Tensor。各空间轴分别计算插值权重，再按各轴权重的乘积进行加权求和。

**表 1** 公式参数说明<a id="公式参数说明_7"></a>

<a name="table76401552018"></a>

| 参数 | 参数说明 |
| --- | --- |
| src | 源输入Tensor。 |
| dst | 目标Tensor。 |
| n | 待采样的维度1。 |
| c | 待采样的维度2。 |
| ih | 输入高度。 |
| iw | 输入宽度。 |
| oh | 输出高度。 |
| ow | 输出宽度。 |

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

前向（FWD\_D）和反向（BWD\_D）支持的数据类型如下，数据类型组合须通过`ValidateInput`校验。示例使用f32。

<a name="table1614610477371"></a>

| 传播方向 | src数据类型 | dst数据类型 | diff_dst数据类型 | diff_src数据类型 |
| --- | --- | --- | --- | --- |
| FWD_D | f32、f16、bf16、s32、s8、u8 | f32、f16、bf16、s32、s8、u8 | - | - |
| BWD_D | - | - | f32、f16、bf16、s32、s8、u8 | f32、f16、bf16、s32、s8、u8 |

**数据排布<a name="section93424011482"></a>**

支持3维至5维 Tensor，数据排布如下。数据排布组合须通过`ValidateInput`校验。

<a name="table632335215406"></a>

| Tensor维度 | tag(src/dst/diff_dst/diff_src) |
| --- | --- |
| 3维 Tensor | abc、acb |
| 4维 Tensor | abcd、acdb |
| 5维 Tensor | abcde、acdeb |

**参数约束<a name="section48721810144817"></a>**

<a name="table2056216016538"></a>

| 字段 | 取值 |
| --- | --- |
| --dir | FWD_D [default]，BWD_D |
| --sdt | f32 [default]，f16，bf16，s32，s8，u8 |
| --ddt | f32 [default]，f16，bf16，s32，s8，u8 |
| --alg | nearest [default]，linear |
| --tag | axb [default]，abx |

输入输出的数据排布必须相同，空间维度尺寸可以不同。

输入输出形状示例如下：

- 5维：mb4\_ic8\_id4od8\_ih4oh8\_iw4ow8，输入4x8x4x4x4，输出4x8x8x8x8
- 4维：mb4\_ic8\_ih4oh8\_iw4ow8，输入4x8x4x4，输出4x8x8x8
- 3维：mb4\_ic8\_iw4ow8，输入4x8x4，输出4x8x8

空间维度id、ih、iw、od、oh、ow过大时，可能产生数值精度误差。建议各维度尺寸不超过20000。

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo dstInfo{Shape{1, 1, 4, 4}, F32::F32, Layout::ABCD};
    ResamplingLayerFWD resize(srcInfo, dstInfo, ResamplingAlg::NEAREST_NEIGHBOR);
    float src[] = {1, 2, 3, 4}, dst[16]{};
    resize.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

本例在两个空间维度上均放大2倍。最近邻插值将每个输入元素复制到对应的2×2区域。

最近邻反向示例（将4×4输出梯度累加到2×2输入）：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo diffDstInfo{Shape{1, 1, 4, 4}, F32::F32, Layout::ABCD};
    TensorInfo diffSrcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    ResamplingLayerBWD resizeBwd(diffDstInfo, diffSrcInfo, ResamplingAlg::NEAREST_NEIGHBOR);
    float diffDst[16];
    std::fill_n(diffDst, 16, 1.0f);
    float diffSrc[4]{};
    resizeBwd.Run(diffDst, diffSrc);

    Print("diffSrc", diffSrc);
    return 0;
}
```

反向构造函数依次接收输出梯度`diff_dst`和输入梯度`diff_src`的TensorInfo。`LINEAR`反向按插值权重向相邻输入位置累加梯度。

线性插值的一维空间示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo lineSrcInfo{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    TensorInfo lineDstInfo{Shape{1, 1, 4}, F32::F32, Layout::ABC};
    ResamplingLayerFWD linear(lineSrcInfo, lineDstInfo, ResamplingAlg::LINEAR);
    ResamplingLayerBWD linearBwd(lineDstInfo, lineSrcInfo, ResamplingAlg::LINEAR);
    float lineSrc[] = {0, 4}, lineDst[4]{};
    float lineDiffDst[] = {1, 1, 1, 1}, lineDiffSrc[2]{};
    linear.Run(lineSrc, lineDst);
    linearBwd.Run(lineDiffDst, lineDiffSrc);

    Print("lineDst", lineDst);
    Print("lineDiffSrc", lineDiffSrc);
    return 0;
}
```

四个输出位置对应的输入坐标为`[-0.25, 0.25, 0.75, 1.25]`，超出输入范围的位置使用端点值。

#### Shuffle

##### 功能描述

**算子功能<a name="section137813644720"></a>**

沿指定维度对Tensor进行数据混洗。

**算子公式<a name="section1787522511317"></a>**

数学表达式为：

$$
\mathrm{dst}(ou,c,in) = \mathrm{src}(ou,c^{\prime},in).
$$

其中，c′与c的关系为：

$$
c = u + v\frac{C}{G}.
$$

$$
c^{\prime}=uG+v.
$$

其中：

$$
0\le u<\frac{C}{G}, \qquad 0\le v<G.
$$

**表 1** 公式参数说明<a id="公式参数说明_8"></a>

<a name="table76401552018"></a>

| 参数 | 参数说明 |
| --- | --- |
| src | 源输入Tensor。 |
| dst | 目标Tensor。 |
| c | 混洗轴上的索引。 |
| `ou` | 最外层索引。 |
| `in` | 最内层索引。 |

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

支持的数据类型如下，src和dst的数据类型必须一致。

<a name="table1614610477371"></a>

| 传播方向 | src数据类型 | dst数据类型 |
| --- | --- | --- |
| FWD_D | f32 | f32 |
| FWD_D | f16 | f16 |
| FWD_D | bf16 | bf16 |
| FWD_D | s32 | s32 |
| FWD_D | s8 | s8 |
| FWD_D | u8 | u8 |

**数据排布<a name="section93424011482"></a>**

支持1维至5维 Tensor，输入与输出Tensor的形状和数据排布须一致。支持的数据排布如下。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 1维 Tensor | a | a |
| 2维 Tensor | ab、ba | ab、ba |
| 3维 Tensor | abc、acb、bac、bca、cab、cba | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

**参数约束<a name="section48721810144817"></a>**

<a name="table117509316375"></a>

| 字段 | 含义 | 取值范围 |
| --- | --- | --- |
| --dir | 传播方向。 | 默认值：FWD_D |
| --dt | src和dst数据类型。 | 默认值：f32 f16 bf16 s32 s8 u8 |
| --tag | src和dst数据内存排布。 | a ab ba abc acb bac bca cab cba abcd abdc acbd acdb adbc adcb bacd bcda cdab cdba dcab abcde abced abdec acbde acdeb adecb bacde bcdea cdeab cdeba decab |
| --axis | 轴心所在维度。 | 取值范围[0, Tensor维度-1] |
| --group | 分组大小。 | 大于等于1的整数，且能整除混洗轴的长度。 |
| [shuffle_desc] | src和dst规模。 | N1xN2xN3…xN5 |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 4}, F32::F32, Layout::AB};
    ShuffleLayer shuffle(info, info, 1, 2);
    float src[] = {1, 2, 3, 4}, dst[4]{};
    shuffle.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

本例将长度为4的混洗轴分成2组。分组数须能整除混洗轴的长度。`ShuffleLayer`仅提供前向`Run`接口。

#### Reorder

##### 功能描述

**算子功能<a name="section137813644720"></a>**

对Tensor进行数据排布重排、数据类型转换和缩放。

**算子公式<a name="section94655517136"></a>**

数学表达式为：

$$
\mathrm{dst}_{\pi(i)} = \operatorname{convert}_{\mathrm{dst}}\!\left(\alpha\,\mathrm{src}_i\right).
$$

其中，`pi`为源、目标数据排布及步长（stride）确定的索引映射。`Run`的缩放参数`alpha`默认值为1。`alpha!=1`的通用缩放路径使用F32临时值；`alpha==1`时可直接转换或复制元素。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 1** 支持的参数数据类型<a id="支持的参数数据类型"></a>

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s32 | s32 |
| s8 | s8 |
| u8 | u8 |

下表列出相同数据类型的常用组合。数据类型转换须使用`ReorderLayer`支持的组合。

**数据排布<a name="section93424011482"></a>**

支持1维至5维 Tensor，数据排布如下。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 1维 Tensor | a | a |
| 2维 Tensor | ab、ba | ab、ba |
| 3维 Tensor | abc、acb、bac、bca、cab、cba | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{2, 2}, F32::F32, Layout::AB};
    ReorderLayer reorder(info, info);
    float src[] = {1, 2, 3, 4}, dst[4]{};
    reorder.Run(src, dst, 0.5f);

    Print("dst", dst);
    return 0;
}
```

目标`TensorInfo`指定输出的数据排布和数据类型，`alpha`指定缩放系数。

数据排布和类型转换不改变逻辑形状，物理存储顺序由目标数据排布确定：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo abInfo{Shape{2, 3}, F32::F32, Layout::AB};
    TensorInfo baInfo{Shape{2, 3}, F32::S32, Layout::BA};
    ReorderLayer toBA(abInfo, baInfo);
    float ab[] = {1, 2, 3, 4, 5, 6};
    std::int32_t ba[6]{};
    toBA.Run(ab, ba);

    Print("ba", ba);
    return 0;
}
```

本例将F32转换为S32，并将物理排布由`ab`改为`ba`。逻辑矩阵仍为`[[1,2,3],[4,5,6]]`。

#### Pool

##### 功能描述

**算子功能<a name="section137813644720"></a>**

执行最大池化或平均池化，减小Tensor的空间尺寸。

**算子公式<a name="section_pool_formula"></a>**

窗口起始索引为：

$$
i = os-p_l+k(d+1).
$$

输出尺寸为：

$$
O = \left\lfloor\frac{I+p_l+p_r-\bigl((K-1)(d+1)+1\bigr)}{s}\right\rfloor+1.
$$

设有效窗口元素集合为V，池化结果为：

$$
Y_o = \begin{cases}
\displaystyle\max_{i\in V}X_i, & \mathrm{MAX}, \\[4pt]
\displaystyle\frac{\sum_{i\in V}X_i}{\prod_a K_a}, & \mathrm{AVG\_INCLUDE\_PADDING}, \\[8pt]
\displaystyle\frac{\sum_{i\in V}X_i}{\lvert V\rvert}, & \mathrm{AVG\_EXCLUDE\_PADDING}.
\end{cases}
$$

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

<a name="table57399501403"></a>

| 传播方向 | src数据类型 | dst数据类型 | alg类型 |
| --- | --- | --- | --- |
| forward/backward | f32 | f32 | MAX、AVG_INCLUDE_PADDING、AVG_EXCLUDE_PADDING |
| forward/backward | f16 | f16 | MAX、AVG_INCLUDE_PADDING、AVG_EXCLUDE_PADDING |
| forward/backward | bf16 | bf16 | MAX、AVG_INCLUDE_PADDING、AVG_EXCLUDE_PADDING |
| forward | s8 | s8 | MAX、AVG_INCLUDE_PADDING、AVG_EXCLUDE_PADDING |
| forward | u8 | u8 | MAX、AVG_INCLUDE_PADDING、AVG_EXCLUDE_PADDING |
| forward | s32 | s32 | MAX、AVG_INCLUDE_PADDING、AVG_EXCLUDE_PADDING |

**数据排布<a name="section93424011482"></a>**

支持1维、2维、3维空间池化，对应`[N,C,W]`、`[N,C,H,W]`、`[N,C,D,H,W]`，即3维至5维 Tensor。输入输出数据排布必须一致，且为标准ABX或AXB排布。stride、kernel、dilation、左右padding的长度均等于空间维度数。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 3维 Tensor | abc、acb | 与src相同 |
| 4维 Tensor | abcd、acdb | 与src相同 |
| 5维 Tensor | abcde、acdeb | 与src相同 |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo dstInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    PoolingLayerFWD pool(Propagation::FORWARD_INFERENCE, PoolingFunction::MAX,
        srcInfo, dstInfo, Shape{1, 1}, Shape{2, 2}, Shape{0, 0}, Shape{0, 0}, Shape{0, 0});
    float src[] = {1, 3, 2, 4}, dst[1]{};
    pool.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

##### 训练工作空间与反向示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 1, 2, 2}, F32::F32, Layout::ABCD};
    TensorInfo dstInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    float src[] = {1, 3, 2, 4};
    PoolingLayerFWD trainPool(Propagation::FORWARD_TRAINING, PoolingFunction::MAX,
        srcInfo, dstInfo, Shape{1, 1}, Shape{2, 2}, Shape{0, 0}, Shape{0, 0}, Shape{0, 0});
    float trainDst[1]{};
    std::uint8_t workspace[1]{};  // 2x2窗口的索引使用U8
    trainPool.Run(src, trainDst, workspace);

    PoolingLayerBWD poolBwd(PoolingFunction::MAX, srcInfo, dstInfo,
        Shape{1, 1}, Shape{2, 2}, Shape{0, 0}, Shape{0, 0}, Shape{0, 0});
    float diffDst[] = {1}, diffSrc[4]{};
    poolBwd.Run(diffSrc, diffDst, workspace);

    Print("trainDst", trainDst);
    Print("diffSrc", diffSrc);
    return 0;
}
```

MAX训练前向将最大值索引保存在工作空间。反向使用该工作空间，将输出梯度写入窗口内最大值对应的位置。平均池化反向可传入空指针。

两种平均池化的填充示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo avgInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    PoolingLayerFWD avgInclude(Propagation::FORWARD_INFERENCE, PoolingFunction::AVG_INCLUDE_PADDING,
        avgInfo, avgInfo, Shape{1}, Shape{3}, Shape{0}, Shape{1}, Shape{1});
    PoolingLayerFWD avgExclude(Propagation::FORWARD_INFERENCE, PoolingFunction::AVG_EXCLUDE_PADDING,
        avgInfo, avgInfo, Shape{1}, Shape{3}, Shape{0}, Shape{1}, Shape{1});
    float avgSrc[] = {4}, includeDst[1]{}, excludeDst[1]{};
    avgInclude.Run(avgSrc, includeDst);
    avgExclude.Run(avgSrc, excludeDst);

    Print("includeDst", includeDst);
    Print("excludeDst", excludeDst);
    return 0;
}
```

窗口包含1个输入元素和2个填充元素。`AVG_INCLUDE_PADDING`的分母为3，`AVG_EXCLUDE_PADDING`的分母为1。

#### Batch Normalization（bnormal）

##### 功能描述

**算子功能<a name="section137813644720"></a>**

对Tensor进行批归一化计算。

**算子公式<a name="section1926583913127"></a>**

数学表达式为：

$$
\begin{aligned}
\mu_c&=\frac{1}{M}\sum_{n,s}x_{n,c,s},\\
\sigma^2_c&=\frac{1}{M}\sum_{n,s}\left(x_{n,c,s}-\mu_c\right)^2,\\
y_{n,c,s}&=\gamma_c\frac{x_{n,c,s}-\mu_c}{\sqrt{\sigma^2_c+\varepsilon}}+\beta_c.
\end{aligned}
$$

其中，`M`为通道`c`参与统计的元素数量，`s`遍历除通道外的空间或序列位置。未设置`USE_GLOBAL_STATS`时，计算当前输入的均值和方差；设置时，使用调用方传入的统计量。接口不维护跨批次的移动平均值。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

<a name="table5676154241615"></a>

| 传播方向 | src / dst数据类型 |
| --- | --- |
| `FORWARD_INFERENCE` / `FORWARD_TRAINING` | f32、bf16、f16、s8；输入输出TensorInfo相同。 |
| `BACKWARD_DATA` | f32、bf16、f16；src、diff_dst、diff_src的TensorInfo相同，scale/shift梯度使用F32。 |

`BatchNormalizationLayerBWD`使用`Propagation::BACKWARD_DATA`，不支持`Propagation::BACKWARD`。计算scale/shift梯度时，需提供对应的输出缓冲区。

**数据排布<a name="section93424011482"></a>**

支持2维至5维 Tensor，输入包含批次和通道两个逻辑维度，输入输出数据排布相同。统计量和scale/shift均包含C个F32元素。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 2维 Tensor | ab、ba | ab、ba |
| 3维 Tensor | abc、acb、bac、bca、cab、cba | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo statInfo{Shape{2}, F32::F32, Layout::A};
    TensorInfo scaleInfo{Shape{2}, F32::F32, Layout::A};
    BatchNormalizationLayerFWD bn(Propagation::FORWARD_INFERENCE, srcInfo, statInfo,
        scaleInfo, srcInfo, NormalizationFlags::USE_GLOBAL_STATS |
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float src[] = {1, 2, 3, 4};
    float scale[] = {1, 1}, shift[] = {0, 0};
    float mean[] = {1.5f, 3.5f}, variance[] = {0.25f, 0.25f};
    float dst[4]{};
    bn.Run(src, dst, scale, shift, mean, variance, false, 1.0e-5f);

    Print("dst", dst);
    return 0;
}
```

本例按两个通道分别归一化，`epsilon=1e-5`。前向输入另支持S8，统计量和scale/shift的TensorInfo使用F32。

训练反向示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo statInfo{Shape{2}, F32::F32, Layout::A};
    TensorInfo scaleInfo{Shape{2}, F32::F32, Layout::A};
    float src[] = {1, 2, 3, 4};
    float scale[] = {1, 1};
    float mean[] = {1.5f, 3.5f}, variance[] = {0.25f, 0.25f};
    TensorInfo diffDstInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo diffSrcInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo diffScaleShiftInfo{Shape{2}, F32::F32, Layout::A};
    BatchNormalizationLayerBWD bnBwd(Propagation::BACKWARD_DATA, srcInfo, diffDstInfo,
        statInfo, scaleInfo, diffSrcInfo, diffScaleShiftInfo,
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float diffDst[] = {1, 1, 1, 1};
    float diffSrc[4]{}, diffScale[2]{}, diffShift[2]{};
    bnBwd.Run(src, diffDst, mean, variance, scale, diffSrc,
        diffScale, diffShift, 1.0e-5f);

    Print("diffSrc", diffSrc);
    Print("diffScale", diffScale);
    Print("diffShift", diffShift);
    return 0;
}
```

未设置`USE_GLOBAL_STATS`时，反向传播按当前批次统计量计算scale/shift梯度。设置时，仅使用传入的统计量计算`diffSrc`。

训练前向与融合ReLU示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo statInfo{Shape{2}, F32::F32, Layout::A};
    TensorInfo scaleInfo{Shape{2}, F32::F32, Layout::A};
    float src[] = {1, 2, 3, 4};
    float scale[] = {1, 1}, shift[] = {0, 0};
    BatchNormalizationLayerFWD trainBn(Propagation::FORWARD_TRAINING, srcInfo, statInfo,
        scaleInfo, srcInfo, NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT |
        NormalizationFlags::FUSE_NORM_RELU);
    float trainDst[4]{}, trainMean[2]{}, trainVariance[2]{};
    std::uint8_t reluWorkspace[4]{};  // 每个输出元素一个字节
    trainBn.Run(src, trainDst, scale, shift, trainMean, trainVariance, true, 1.0e-5f,
        reluWorkspace);

    Print("trainMean", trainMean);
    Print("trainVariance", trainVariance);
    Print("trainDst", trainDst);
    return 0;
}
```

融合ReLU的训练前向需提供工作空间。反向传播需使用相同标志，并传入前向保存的工作空间。

#### Local Response Normalization（lrn）

##### 功能描述

**算子功能<a name="section137813644720"></a>**

执行局部响应归一化。`LRNormAlgorithmKind`支持`WITHIN`和`ACROSS`两种算法。`localSize`必须大于0，输入输出Tensor的形状、数据排布和数据类型必须一致。

**算子公式<a name="section551296171214"></a>**

`ACROSS`（跨通道窗口）的数学表达式为：

$$
\mathrm{dst}_i=\mathrm{src}_i\left(k+\frac{\alpha}{\mathrm{size}}\sum_{j\in W_i}\mathrm{src}_j^2\right)^{-\beta},
\qquad \mathrm{size}=\mathrm{localSize}
$$

`WITHIN`（空间窗口）的数学表达式为：

$$
\mathrm{dst}_i=\mathrm{src}_i\left(k+\frac{\alpha}{\mathrm{size}}\sum_{j\in W_i}\mathrm{src}_j^2\right)^{-\beta},
\qquad \mathrm{size}=\mathrm{localSize}^{\mathrm{numDims}-2}
$$

`ACROSS`中的`W_i`表示以当前通道为中心的通道窗口，`WITHIN`中的`W_i`表示各空间轴上的局部窗口。

窗口每侧半径为`floor((localSize-1)/2)`，超出Tensor边界的位置不参与求和，归一化分母仍使用`size`。建议`localSize`取正奇数，使完整窗口宽度等于`localSize`。

令 $\omega_i=k+\frac{\alpha}{\mathrm{size}}\sum_{j\in W_i}\mathrm{src}_j^2$，反向公式为：

$$
\mathrm{diff\_src}_j
=\mathrm{diff\_dst}_j\,\omega_j^{-\beta}
-\frac{2\alpha\beta}{\mathrm{size}}\,\mathrm{src}_j
\sum_{i:\,j\in W_i}\mathrm{diff\_dst}_i\,\mathrm{src}_i\,\omega_i^{-\beta-1}
$$

**表 1** 公式参数说明<a id="公式参数说明_9"></a>

<a name="table153896413116"></a>

| 参数 | 描述 |
| --- | --- |
| dst | 目标Tensor。 |
| src | 输入Tensor。 |
| k | 局部常数。 |
| alpha | 响应缩放系数。 |
| beta | 幂指数，结果使用该指数的负值。 |

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 2** 支持的参数数据类型<a id="支持的参数数据类型_1"></a>

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**数据排布<a name="section93424011482"></a>**

支持3维至5维 Tensor，数据排布如下。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 3维 Tensor | abc、acb、bac、bca、cab、cba | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    LocalResponseNormalizationLayerFWD lrn(info, info, 1.0f, 0.5f, 1.0f, 1,
        LRNormAlgorithmKind::WITHIN);
    float src[] = {1, 4}, dst[2]{};
    lrn.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

本例的`WITHIN`窗口仅包含当前元素。取`alpha=1`、`beta=0.5`、`k=1`、`localSize=1`时，计算式为`x / sqrt(1+x*x)`。

LRN反向示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo info{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    float src[] = {1, 4};
    TensorInfo diffDstInfo{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    TensorInfo diffSrcInfo{Shape{1, 1, 2}, F32::F32, Layout::ABC};
    LocalResponseNormalizationLayerBWD lrnBwd(info, diffDstInfo, diffSrcInfo,
        1.0f, 0.5f, 1.0f, 1, LRNormAlgorithmKind::WITHIN);
    float diffDst[] = {1, 1}, diffSrc[2]{};
    lrnBwd.Run(src, diffDst, diffSrc);

    Print("diffSrc", diffSrc);
    return 0;
}
```

本例导数为`(1+x*x)^(-3/2)`。

跨通道示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo acrossInfo{Shape{1, 2, 1}, F32::F32, Layout::ABC};
    LocalResponseNormalizationLayerFWD acrossLrn(acrossInfo, acrossInfo, 1.0f, 0.5f,
        1.0f, 3, LRNormAlgorithmKind::ACROSS);
    float acrossSrc[] = {1, 2}, acrossDst[2]{};
    acrossLrn.Run(acrossSrc, acrossDst);

    Print("acrossDst", acrossDst);
    return 0;
}
```

两个通道的窗口元素平方和均为`1²+2²`。边界处只有两个有效通道，计算分母时按`size=3`取`sqrt(1+5/3)`。

#### Reduction

##### 功能描述

**算子功能<a name="section137813644720"></a>**

在Tensor的一个或多个维度上执行指定的规约操作，支持MAX、MIN、SUM、MUL、MEAN及四种`NORM_LP_*`范数操作。

**算子公式<a name="section357614211117"></a>**

数学表达式为：

$$
S_f=\sum_{r\in R(f)}\lvert\mathrm{src}_r\rvert^p
$$

$$
\begin{aligned}
\mathrm{NORM\_LP\_SUM}&=\left(S_f+\varepsilon\right)^{1/p},&
\mathrm{NORM\_LP\_MAX}&=\max\left(S_f,\varepsilon\right)^{1/p},\\
\mathrm{NORM\_LP\_POWER\_P\_SUM}&=S_f+\varepsilon,&
\mathrm{NORM\_LP\_POWER\_P\_MAX}&=\max\left(S_f,\varepsilon\right).
\end{aligned}
$$

MAX、MIN、SUM、MUL和MEAN分别对规约集合R(f)执行相应操作。

**表 1** reduce\_op算法操作<a id="reduce\_op算法操作"></a>

<a name="table1429931423412"></a>

| reduce_op | 功能 |
| --- | --- |
| MAX | $\max_{r\in R(f)}\mathrm{src}_r$：获取Tensor在规约维度上的最大值。 |
| MIN | $\min_{r\in R(f)}\mathrm{src}_r$：获取Tensor在规约维度上的最小值。 |
| SUM | $\sum_{r\in R(f)}\mathrm{src}_r$：获取Tensor在规约维度上的元素加和。 |
| MUL | $\prod_{r\in R(f)}\mathrm{src}_r$：获取Tensor在规约维度上的元素乘积。 |
| MEAN | $\frac{1}{\lvert R(f)\rvert}\sum_{r\in R(f)}\mathrm{src}_r$：获取Tensor在规约维度上的元素平均值。 |
| NORM_LP_MAX | $\max\left(S_f,\varepsilon\right)^{1/p}$。 |
| NORM_LP_SUM | $\left(S_f+\varepsilon\right)^{1/p}$。 |
| NORM_LP_POWER_P_MAX | $\max\left(S_f,\varepsilon\right)$。 |
| NORM_LP_POWER_P_SUM | $S_f+\varepsilon$。 |

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 2** 支持的参数数据类型<a id="支持的参数数据类型_2"></a>

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**数据排布<a name="section93424011482"></a>**

支持1维至5维 Tensor维度，具体数据排布如下。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 1维 Tensor | a | a |
| 2维 Tensor | ab | ab |
| 3维 Tensor | abc | abc |
| 4维 Tensor | abcd | abcd |
| 5维 Tensor | abcde | abcde |

**参数约束<a name="section48721810144817"></a>**

dst Tensor在规约维度上的长度必须为1。例如：

- 对于5维 src Tensor 5x6x7x8x9与5维 dst Tensor 1x1x1x1x1，表示规约的维度为整个Tensor（第1维-第5维）。
- 对于5维 src Tensor 5x6x7x8x9与5维 dst Tensor 5x6x7x8x1，表示规约的维度为最内维（第5维）。

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo dstInfo{Shape{1, 1}, F32::F32, Layout::AB};
    ReductionLayer reduce(srcInfo, dstInfo, ReductionFunction::SUM);
    float src[] = {1, 2, 3, 4}, dst[1]{};
    reduce.Run(src, dst);

    Print("dst", dst);
    return 0;
}
```

`p`和`eps`仅用于四种`NORM_LP_*`范数操作。

以下示例使用相同输入运行全部规约算法。`p=2`和`eps=1`仅影响`NORM_LP_*`范数操作。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{2, 2}, F32::F32, Layout::AB};
    TensorInfo dstInfo{Shape{1, 1}, F32::F32, Layout::AB};
    float src[] = {1, 2, 3, 4};
    ReductionFunction algorithms[] = {
        ReductionFunction::MAX, ReductionFunction::MIN, ReductionFunction::SUM,
        ReductionFunction::MUL, ReductionFunction::MEAN,
        ReductionFunction::NORM_LP_MAX, ReductionFunction::NORM_LP_SUM,
        ReductionFunction::NORM_LP_POWER_P_MAX, ReductionFunction::NORM_LP_POWER_P_SUM
    };
    const char *names[] = {"MAX", "MIN", "SUM", "MUL", "MEAN",
        "NORM_LP_MAX", "NORM_LP_SUM", "NORM_LP_POWER_P_MAX", "NORM_LP_POWER_P_SUM"};
    for (std::size_t i = 0; i < 9; ++i) {
        ReductionLayer op(srcInfo, dstInfo, algorithms[i], 2.0f, 1.0f);
        float value[1]{};
        op.Run(src, value);
        Print(names[i], value);
    }
    return 0;
}
```

本例取`p=2`，因此`S_f=1²+2²+3²+4²=30`。接口不校验`p`和`eps`，调用方须确保参数满足范数计算要求，例如`p>0`、`eps>=0`。

#### PReLU

##### 功能描述

**算子功能<a name="section137813644720"></a>**

参数化修正线性单元算子，使用可训练的斜率参数处理负输入。

**算子公式<a name="section2679111817111"></a>**

前向数学表达式为：

$$
y_i = \begin{cases}
x_i, & x_i\ge 0, \\
w_{\operatorname{map}(i)}x_i, & x_i<0.
\end{cases}
$$

反向数学表达式为：

$$
\begin{aligned}
\mathrm{d}x_i &= \begin{cases}
\mathrm{d}y_i, & x_i>0, \\
w_{\operatorname{map}(i)}\mathrm{d}y_i, & x_i\le 0,
\end{cases} \\[6pt]
\mathrm{d}w_j &= \sum_{i:\,\operatorname{map}(i)=j}\min(x_i,0)\,\mathrm{d}y_i.
\end{aligned}
$$

前向在x=0时返回输入值；反向在x<=0时使用weight分支。

weight与输入Tensor的维度数须相同；各维度长度须与输入一致或为1，长度为1时按广播规则使用。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 1** 支持的参数数据类型<a id="支持的参数数据类型_3"></a>

下表列出常用数据类型组合。其他组合取决于类型转换路径和目标平台。

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s32 | s32 |
| s8 | s8 |
| u8 | u8 |

**数据排布<a name="section93424011482"></a>**

支持1维至5维 Tensor维度，具体数据排布如下。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 1维 Tensor | a | a |
| 2维 Tensor | ab、ba | ab、ba |
| 3维 Tensor | abc、acb、bac、bca、cab、cba | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo weiInfo{Shape{1, 2}, F32::F32, Layout::AB};
    PReLULayerFWD prelu(srcInfo, weiInfo, srcInfo);
    float src[] = {-2, 1}, wei[] = {0.1f, 0.2f}, dst[2]{};
    prelu.Run(src, wei, dst);

    Print("dst", dst);
    return 0;
}
```

形状为`{1,1}`的单个斜率可广播到整个Tensor。

PReLU反向示例：

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo weiInfo{Shape{1, 2}, F32::F32, Layout::AB};
    float src[] = {-2, 1}, wei[] = {0.1f, 0.2f};
    TensorInfo diffSrcInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo diffWeiInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo diffDstInfo{Shape{1, 2}, F32::F32, Layout::AB};
    PReLULayerBWD preluBwd(srcInfo, diffSrcInfo, weiInfo, diffWeiInfo, diffDstInfo);
    float diffDst[] = {3, 4}, diffSrc[2]{}, diffWei[2]{};
    preluBwd.Run(src, diffSrc, wei, diffWei, diffDst);

    Print("diffSrc", diffSrc);
    Print("diffWei", diffWei);
    return 0;
}
```

负输入对应的输入梯度为`wei*diffDst`，其符号由斜率和输出梯度决定。

#### Binary

##### 功能描述

**算子功能<a name="section137813644720"></a>**

对两个输入Tensor逐元素执行二元运算，支持数据类型转换和数据重排。

**算子公式<a name="section47591642191011"></a>**

数学表达式为：

$$
\mathrm{dst}_i = \operatorname{convert}_{\mathrm{dst}}\!\left(
\operatorname{op}\!\left(
\mathrm{scale}_0\,\mathrm{src}_{0,\pi_0(i)},\,
\mathrm{scale}_1\,\mathrm{src}_{1,\pi_1(i)}
\right)\right).
$$

输入轴长度为1时，`pi_0`或`pi_1`按广播规则映射元素。`scale_0`和`scale_1`为`Run`的输入缩放系数，默认均为1。类型转换或缩放计算使用F32临时缓冲区；相同F16类型且无缩放时可使用F16计算，相同S64类型且无缩放时使用整数计算路径。

**表 1** op操作<a id="op操作"></a>

`BinaryFunction`支持的操作如下表所示。输入Tensor的维度数必须相同，长度为1的维度可广播至输出。

<a name="table1429931423412"></a>

| binary_op | 功能 |
| --- | --- |
| ADD | 相加 |
| DIV | 相除 |
| MAX | 逐元素最大值 |
| MIN | 逐元素最小值 |
| MUL | 相乘 |
| SUB | 相减 |
| GE | 大于等于 |
| GT | 大于 |
| LE | 小于等于 |
| LT | 小于 |
| EQ | 等于 |
| NE | 不等于 |
| FLOORMOD | 向下取模 |

Binary算子不区分前向和反向。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 2** 支持的参数数据类型<a id="支持的参数数据类型_4"></a>

输入和输出支持不同元素类型及数据排布，转换组合受计算路径和目标平台约束。下表列出常用组合。

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s32 | s32 |
| s8 | s8 |
| u8 | u8 |

**数据排布<a name="section93424011482"></a>**

支持1维至5维 Tensor，常用数据排布如下表所示。输入和输出可使用受支持的不同排布。

<a name="table632335215406"></a>

| Tensor维度 | src0/src1数据排布 | dst数据排布 |
| --- | --- | --- |
| 1维 Tensor | a | a |
| 2维 Tensor | ab、ba | ab、ba |
| 3维 Tensor | abc、acb、bac、bca、cab、cba | abc、acb、bac、bca、cab、cba |
| 4维 Tensor | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab | abcd、abdc、acbd、acdb、adbc、adcb、bacd、bcda、cdab、cdba、dcab |
| 5维 Tensor | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab | abcde、abced、abdec、acbde、acdeb、adecb、bacde、bcdea、cdeab、cdeba、decab |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo aInfo{Shape{1, 2}, F32::F32, Layout::AB};
    TensorInfo bInfo{Shape{1, 1}, F32::F32, Layout::AB};
    TensorInfo outInfo{Shape{1, 2}, F32::F32, Layout::AB};
    BinaryLayer add(aInfo, bInfo, outInfo, BinaryFunction::ADD);
    float a[] = {1, 2}, b[] = {10}, out[2]{};
    add.Run(a, b, out);

    Print("out", out);
    return 0;
}
```

以下示例运行全部`BinaryFunction`操作，并演示广播及比较结果。比较结果中，1表示真，0表示假。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo allInfo{Shape{1, 3}, F32::F32, Layout::AB};
    TensorInfo scalarInfo{Shape{1, 1}, F32::F32, Layout::AB};
    float lhs[] = {-7, 3, 7}, rhs[] = {3};
    BinaryFunction functions[] = {
        BinaryFunction::ADD, BinaryFunction::DIV, BinaryFunction::MAX, BinaryFunction::MIN,
        BinaryFunction::MUL, BinaryFunction::SUB, BinaryFunction::GE, BinaryFunction::GT,
        BinaryFunction::LE, BinaryFunction::LT, BinaryFunction::EQ, BinaryFunction::NE,
        BinaryFunction::FLOORMOD
    };
    const char *names[] = {"ADD", "DIV", "MAX", "MIN", "MUL", "SUB", "GE", "GT",
        "LE", "LT", "EQ", "NE", "FLOORMOD"};
    for (std::size_t i = 0; i < 13; ++i) {
        BinaryLayer op(allInfo, scalarInfo, allInfo, functions[i]);
        float values[3]{};
        op.Run(lhs, rhs, values);
        Print(names[i], values);
    }
    return 0;
}
```

`FLOORMOD`按向下取整定义，数学表达式为`a-floor(a/b)*b`。

输入缩放在二元运算前执行。对第一个示例调用`add.Run(a, b, out, 2.0f, 0.5f)`，结果为`[7, 9]`。

#### RNN

##### 功能描述

**算子功能<a name="section137813644720"></a>**

循环神经网络算子，按时间步处理序列数据并更新隐藏状态。

**算子公式<a name="section11677175919911"></a>**

门控计算由`RnnAlgorithm`指定。各算法的核心公式如下，其中下标`t`表示时间步，$\odot$表示逐元素乘法，矩阵与向量并置表示矩阵乘法。

普通RNN：

$$
\begin{aligned}
a_t &= W_x x_t + W_h h_{t-1} + b, \\
h_t &= \phi(a_t).
\end{aligned}
$$

LSTM：

$$
\begin{aligned}
i_t &= \operatorname{sigmoid}(W_i x_t + U_i h_{t-1} + b_i), \\
f_t &= \operatorname{sigmoid}(W_f x_t + U_f h_{t-1} + b_f), \\
o_t &= \operatorname{sigmoid}(W_o x_t + U_o h_{t-1} + b_o).
\end{aligned}
$$

$$
\begin{aligned}
g_t &= \tanh(W_g x_t + U_g h_{t-1} + b_g), \\
c_t &= f_t \odot c_{t-1} + i_t \odot g_t, \\
h_t &= o_t \odot \tanh(c_t).
\end{aligned}
$$

GRU：

$$
\begin{aligned}
u_t &= \operatorname{sigmoid}(W_u x_t + U_u h_{t-1} + b_u), \\
r_t &= \operatorname{sigmoid}(W_r x_t + U_r h_{t-1} + b_r).
\end{aligned}
$$

$$
\begin{aligned}
n_t &= \tanh\!\left(W_n x_t + U_n(r_t \odot h_{t-1}) + b_n\right), \\
h_t &= u_t \odot h_{t-1} + (1-u_t) \odot n_t.
\end{aligned}
$$

AUGRU使用注意力分数 `a_t` 调整更新门：

$$
\begin{aligned}
u'_t &= (1-a_t)u_t, \\
h_t &= u'_t \odot h_{t-1} + (1-u'_t) \odot n_t.
\end{aligned}
$$

LBR_GRU/LBR_AUGRU先计算候选状态的循环项$q_t=U_b h_{t-1}+b_b$，再使用$r_t\odot q_t$。LBR_AUGRU将$u_t$替换为$u'_t$。Tensor的门顺序和数据排布由`RnnCfg`指定。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 1** 支持的参数数据类型<a id="支持的参数数据类型_5"></a>

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| bf16 | bf16 |

**数据排布<a name="section93424011482"></a>**

固定数据排布。

<a name="table632335215406"></a>

| 输入数据 | 维度 | 排布 |
| --- | --- | --- |
| src_layer | 3 | {time_step, batch, slc} |
| src_iter | 4 | {layer_num, dir, batch, sic} |
| weight_layer | 5 | {layer_num, dir, slc, gates, dhc} |
| weight_iter | 5 | {layer_num, dir, sic, gates, dhc} |
| dst_layer | 3 | {time_step, batch, dst_channels}，单向/双向求和为dic，双向拼接为2*dic |
| dst_iter | 4 | {layer_num, dir, batch, dic} |

`execDir`支持`L2R`、`R2L`、`BI_CONCAT`、`BI_SUM`。单向时`nDir=1`，双向时`nDir=2`。`RnnCfg::dlc`表示每个方向的输出宽度，取值为`dic`；双向拼接时，`dstLayerLd`和输出Tensor的最后一维需容纳`2*dic`个元素。

LSTM的`src_iter_c`和`dst_iter_c`形状为`{layer_num, dir, batch, dhc}`；peephole权重形状为`{layer_num, dir, 3, dhc}`，projection权重形状为`{layer_num, dir, dhc, dic}`。bias形状为`{layer_num, dir, nBias, dhc}`，普通RNN、LSTM、GRU、AUGRU的`nBias=nGates`，LBR_GRU、LBR_AUGRU的`nBias=4`。attention形状为`{time_step, batch}`。

`RnnAlgorithm`支持`RNN`、`LSTM`、`GRU`、`LBR_GRU`、`AUGRU`和`LBR_AUGRU`，激活函数支持`RELU`、`TANH`和`LOGISTIC`。参数约束如下：

- `nGates`：普通RNN为1，LSTM为4，GRU、AUGRU及其LBR变体为3。
- 普通RNN及GRU系列要求`dhc==dic`。
- GRU及其变体要求`sic==dic`；所有算法在`nIter!=1`时均要求`sic==dic`。
- `nLayer!=1`时要求`slc==dic`。

门的存储顺序：LSTM为`[i, f, g, o]`，GRU、AUGRU及其LBR变体为`[u, r, n]`。LBR bias的第4项为候选状态的循环偏置。`ActivateFunctionRNN`仅用于普通RNN，LSTM和GRU系列使用各自的sigmoid、tanh门函数。

前向支持F32和BF16，bias可使用相同类型；BF16路径还支持F32 bias。反向的diffSrc、diffWeight、diffDst和diffBias仅支持F32。AUGRU和LBR_AUGRU必须提供attention。LSTM必须提供输入、输出cell state，peephole和projection权重可选；无projection时要求`dhc==dic`，BF16不支持projection。

##### 使用示例

以下示例运行单层、单步、单批次的普通RNN。`src[0]`和`src[1]`分别为layer、iter输入，`weight[0]`和`weight[1]`分别为对应权重。src、dst指针数组各保留3个槽位，weight指针数组保留4个槽位，未启用的权重填`nullptr`。示例为未使用的cell state分配占位缓冲区。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    RnnCfg cfg{};
    cfg.execDir = Detail::ExecutionDirectionT::L2R;
    cfg.nLayer = cfg.nIter = cfg.nDir = cfg.mb = 1;
    cfg.slc = cfg.sic = cfg.dhc = cfg.dic = cfg.dlc = 1;
    cfg.nGates = 1;
    cfg.weightsLayerLd = cfg.weightsIterLd = 1;
    cfg.scratchGatesLd = cfg.wsGatesLd = cfg.wsStatesLayerLd = cfg.wsStatesIterLd = 1;
    cfg.scratchGatesNld = cfg.wsGatesNld = cfg.mb;
    cfg.srcLayerLd = cfg.slc; cfg.srcIterLd = cfg.sic; cfg.srcIterCLd = 1;
    cfg.dstLayerLd = cfg.dlc; cfg.dstIterLd = cfg.dic; cfg.dstIterCLd = 1;
    cfg.projHtLd = cfg.dhc; cfg.weightsProjectionLd = cfg.dic;
    cfg.nBias = cfg.nGates; cfg.alpha = 0.0f;  // RELU的负半轴斜率
    cfg.wsStatesLayerSize = (cfg.nLayer + 1) * cfg.nDir * (cfg.nIter + 1) * cfg.mb *
        cfg.wsStatesLayerLd * sizeof(float);

    TensorInfo srcInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo weiInfo{Shape{1, 1, 1, 1, 1}, F32::F32, Layout::ABCDE};
    TensorInfo dstInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo biasInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    RnnFWD rnn({srcInfo}, {weiInfo}, {dstInfo}, biasInfo, cfg,
        RnnAlgorithm::RNN, ActivateFunctionRNN::RELU);

    float srcLayer[] = {2.0f}, srcIter[] = {0.0f};
    float weightLayer[] = {0.5f}, weightIter[] = {0.0f};
    float bias[] = {1.0f}, dstLayer[1]{}, dstIter[1]{};
    float srcCell[1]{}, dstCell[1]{};
    const void *src[3] = {srcLayer, srcIter, srcCell};
    const void *weight[4] = {weightLayer, weightIter, nullptr, nullptr};
    void *dst[3] = {dstLayer, dstIter, dstCell};
    rnn.Run(src, weight, dst, bias, nullptr, nullptr);

    Print("dstLayer", dstLayer);
    Print("dstIter", dstIter);
    return 0;
}
```

本例的前向计算为`relu(0.5 * 2 + 0.0 * 0 + 1)`。LSTM还需通过`src[2]`和`dst[2]`提供cell state，`weight[2]`和`weight[3]`分别用于可选的peephole、projection权重。AUGRU和LBR_AUGRU需提供attention。

##### 训练前向与反向示例

以下示例使用单层、单步、单批次、单通道F32数据。训练前向保存工作空间，反向输入为`diff_dst_layer=1`、`diff_dst_iter=0`。工作空间尺寸仅适用于本例，其他配置需按Tensor维度重新计算。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    RnnCfg cfg{};
    cfg.execDir = Detail::ExecutionDirectionT::L2R;
    cfg.nLayer = cfg.nIter = cfg.nDir = cfg.mb = 1;
    cfg.slc = cfg.sic = cfg.dhc = cfg.dic = cfg.dlc = 1;
    cfg.nGates = 1;
    cfg.weightsLayerLd = cfg.weightsIterLd = 1;
    cfg.scratchGatesLd = cfg.wsGatesLd = cfg.wsStatesLayerLd = cfg.wsStatesIterLd = 1;
    cfg.scratchGatesNld = cfg.wsGatesNld = cfg.mb;
    cfg.srcLayerLd = cfg.slc; cfg.srcIterLd = cfg.sic; cfg.srcIterCLd = 1;
    cfg.dstLayerLd = cfg.dlc; cfg.dstIterLd = cfg.dic; cfg.dstIterCLd = 1;
    cfg.projHtLd = cfg.dhc; cfg.weightsProjectionLd = cfg.dic;
    cfg.nBias = cfg.nGates; cfg.alpha = 0.0f;  // RELU的负半轴斜率
    cfg.wsStatesLayerSize = (cfg.nLayer + 1) * cfg.nDir * (cfg.nIter + 1) * cfg.mb *
        cfg.wsStatesLayerLd * sizeof(float);

    TensorInfo srcInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo weiInfo{Shape{1, 1, 1, 1, 1}, F32::F32, Layout::ABCDE};
    TensorInfo dstInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo biasInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};
    RnnFWD rnn({srcInfo}, {weiInfo}, {dstInfo}, biasInfo, cfg,
        RnnAlgorithm::RNN, ActivateFunctionRNN::RELU);

    float srcLayer[] = {2.0f}, srcIter[] = {0.0f};
    float weightLayer[] = {0.5f}, weightIter[] = {0.0f};
    float bias[] = {1.0f}, dstLayer[1]{}, dstIter[1]{};
    float srcCell[1]{}, dstCell[1]{};
    const void *src[3] = {srcLayer, srcIter, srcCell};
    const void *weight[4] = {weightLayer, weightIter, nullptr, nullptr};
    void *dst[3] = {dstLayer, dstIter, dstCell};
    rnn.Run(src, weight, dst, bias, nullptr, nullptr);

    RnnCfg trainCfg = cfg;
    trainCfg.isTraining = true;
    trainCfg.diffWeightsOverwrite = true;
    trainCfg.wsStatesLayerNld = trainCfg.wsHtNld = 1;
    trainCfg.wsHtLd = trainCfg.scratchDiffHtLd = 1;
    trainCfg.wsDiffStatesLayerLd = trainCfg.wsDiffStatesIterLd = 1;
    trainCfg.wsDiffStatesIterCLd = 1;
    trainCfg.diffWeightsLayerLd = trainCfg.diffWeightsIterLd = 1;
    trainCfg.diffWeightsProjectionLd = trainCfg.diffWeightsProjectionNld = 1;
    trainCfg.wsGatesSize = trainCfg.wsHtSize = sizeof(float);
    trainCfg.wsStatesLayerSize = trainCfg.wsStatesIterCSize = 4 * sizeof(float);
    trainCfg.wsDiffStatesLayerSize = trainCfg.wsDiffStatesIterSize = 4 * sizeof(float);
    trainCfg.wsDiffStatesIterCSize = 4 * sizeof(float);
    trainCfg.scratchGatesSize = sizeof(float);
    trainCfg.wsGatesOffset = 0;
    trainCfg.wsHtOffset = trainCfg.wsGatesSize;
    trainCfg.wsStatesLayerOffset = trainCfg.wsHtOffset + trainCfg.wsHtSize;
    trainCfg.wsStatesIterCOffset = trainCfg.wsStatesLayerOffset + trainCfg.wsStatesLayerSize;
    trainCfg.wsGridCompOffset = trainCfg.wsStatesIterCOffset + trainCfg.wsStatesIterCSize;
    trainCfg.wsBiasOffset = trainCfg.wsGridCompOffset;  // 普通RNN没有grid buffer
    std::vector<float> trainWorkspace(trainCfg.wsBiasOffset / sizeof(float), 0.0f);

    RnnFWD trainRnn({srcInfo}, {weiInfo}, {dstInfo}, biasInfo, trainCfg,
        RnnAlgorithm::RNN, ActivateFunctionRNN::RELU);
    trainRnn.Run(src, weight, dst, bias, trainWorkspace.data(), nullptr);

    TensorInfo diffBiasInfo = biasInfo;
    RnnBWD rnnBwd({srcInfo}, {weiInfo}, {dstInfo}, biasInfo,
        {srcInfo}, {weiInfo}, {dstInfo}, diffBiasInfo, trainCfg,
        RnnAlgorithm::RNN, ActivateFunctionRNN::RELU);
    float diffDstLayer[] = {1}, diffDstIter[] = {0}, diffDstCell[] = {0};
    float diffSrcLayer[1]{}, diffSrcIter[1]{}, diffSrcCell[1]{};
    float diffWeightLayer[1]{}, diffWeightIter[1]{}, diffBias[1]{};
    const void *diffDst[3] = {diffDstLayer, diffDstIter, diffDstCell};
    void *diffSrc[3] = {diffSrcLayer, diffSrcIter, diffSrcCell};
    void *diffWeight[4] = {diffWeightLayer, diffWeightIter, nullptr, nullptr};
    const void *fwdDst[3] = {dstLayer, dstIter, dstCell};
    rnnBwd.Run(src, weight, fwdDst, bias, trainWorkspace.data(),
        diffDst, diffSrc, diffWeight, diffBias, nullptr, nullptr);

    Print("diffSrcLayer", diffSrcLayer);
    Print("diffSrcIter", diffSrcIter);
    Print("diffWeightLayer", diffWeightLayer);
    Print("diffWeightIter", diffWeightIter);
    Print("diffBias", diffBias);
    return 0;
}
```

反向须使用前向保存的工作空间。反向权重的数据排布和leading dimension通常与前向不同。本例为标量配置，前向与反向使用相同的设置。其他配置可参考`rnn_fuzz.cpp`中的`SetRnnBwd`。

##### 六种RNN算法的前向示例

以下示例分别运行六种算法。权重和bias均为0，初始隐藏状态为2，LSTM初始cell state为0，AUGRU attention为0.5。各算法分别设置门数、LBR附加bias和LSTM cell state。

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    RnnCfg cfg{};
    cfg.execDir = Detail::ExecutionDirectionT::L2R;
    cfg.nLayer = cfg.nIter = cfg.nDir = cfg.mb = 1;
    cfg.slc = cfg.sic = cfg.dhc = cfg.dic = cfg.dlc = 1;
    cfg.nGates = 1;
    cfg.weightsLayerLd = cfg.weightsIterLd = 1;
    cfg.scratchGatesLd = cfg.wsGatesLd = cfg.wsStatesLayerLd = cfg.wsStatesIterLd = 1;
    cfg.scratchGatesNld = cfg.wsGatesNld = cfg.mb;
    cfg.srcLayerLd = cfg.slc; cfg.srcIterLd = cfg.sic; cfg.srcIterCLd = 1;
    cfg.dstLayerLd = cfg.dlc; cfg.dstIterLd = cfg.dic; cfg.dstIterCLd = 1;
    cfg.projHtLd = cfg.dhc; cfg.weightsProjectionLd = cfg.dic;
    cfg.nBias = cfg.nGates; cfg.alpha = 0.0f;  // RELU的负半轴斜率
    cfg.wsStatesLayerSize = (cfg.nLayer + 1) * cfg.nDir * (cfg.nIter + 1) * cfg.mb *
        cfg.wsStatesLayerLd * sizeof(float);

    TensorInfo srcInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo weiInfo{Shape{1, 1, 1, 1, 1}, F32::F32, Layout::ABCDE};
    TensorInfo dstInfo{Shape{1, 1, 1}, F32::F32, Layout::ABC};
    TensorInfo biasInfo{Shape{1, 1, 1, 1}, F32::F32, Layout::ABCD};

    const char *names[] = {"RNN", "LSTM", "GRU", "LBR_GRU", "AUGRU", "LBR_AUGRU"};
    std::size_t algorithmIndex = 0;
    for (RnnAlgorithm alg : {RnnAlgorithm::RNN, RnnAlgorithm::LSTM,
            RnnAlgorithm::GRU, RnnAlgorithm::LBR_GRU,
            RnnAlgorithm::AUGRU, RnnAlgorithm::LBR_AUGRU}) {
        RnnCfg variant = cfg;
        variant.nGates = alg == RnnAlgorithm::RNN ? 1 : (alg == RnnAlgorithm::LSTM ? 4 : 3);
        variant.isLbr = alg == RnnAlgorithm::LBR_GRU || alg == RnnAlgorithm::LBR_AUGRU;
        variant.nBias = variant.nGates + variant.isLbr;
        variant.weightsLayerLd = variant.weightsIterLd = variant.nGates;
        variant.scratchGatesLd = variant.wsGatesLd = variant.nGates;
        TensorInfo variantWei{Shape(1, 1, 1, variant.nGates, 1), F32::F32, Layout::ABCDE};
        TensorInfo variantBias{Shape(1, 1, variant.nBias, 1), F32::F32, Layout::ABCD};
        RnnFWD op({srcInfo}, {variantWei}, {dstInfo}, variantBias, variant,
            alg, ActivateFunctionRNN::RELU);
        float x[] = {2}, h0[] = {2}, c0[] = {0};
        float wx[4]{}, wh[4]{}, b[4]{};
        float y[1]{}, h1[1]{}, c1[1]{}, attention[] = {0.5f};
        const void *in[3] = {x, h0, c0};
        const void *weights[4] = {wx, wh, nullptr, nullptr};
        void *out[3] = {y, h1, c1};
        op.Run(in, weights, out, b, nullptr, attention);
        Print(names[algorithmIndex++], y);
    }
    return 0;
}
```

各例的`h1`与`y`相同，LSTM的`c1=0`。

示例覆盖六种算法的基本前向和普通RNN的反向。多步、多层、双向及LSTM peephole、projection组合需分别配置Tensor和工作空间。

#### Group Normalization

##### 功能描述

**算子功能<a name="section18490758167"></a>**

用于通道维度的分组归一化。

**算子公式<a name="section410618106713"></a>**

数学表达式为：

$$
\begin{aligned}
m&=\frac{C}{G}\prod_{a=1}^{r}S_a,\\
\mu_{n,g}&=\frac{1}{m}\sum_{i\in\mathcal{G}_{n,g}}x_i,\\
\sigma^2_{n,g}&=\frac{1}{m}\sum_{i\in\mathcal{G}_{n,g}}\left(x_i-\mu_{n,g}\right)^2.
\end{aligned}
$$

$$
y_{n,c,s}=\gamma_c\frac{x_{n,c,s}-\mu_{n,g(c)}}{\sqrt{\sigma^2_{n,g(c)}+\varepsilon}}+\beta_c
$$

输入`src`的形状为$N,C,S_1,\ldots,S_r$，支持2维至5维（$r$可为0至3）。分组数为$G$，$C$必须能被$G$整除。$s$遍历空间或序列位置，$\mathcal{G}_{n,g}$表示批次$n$中第$g$组的全部元素，$g(c)=\lfloor c/C_G\rfloor$。当$r=0$时，空乘积$\prod_{a=1}^{0}S_a=1$。

- $C_G=\frac{C}{G}$。
- $c_g\in[0,C_G)$。
- $\gamma,\beta$：缩放和偏移系数。
- $\mu,\sigma^2$：均值和方差。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 1** 支持的参数数据类型<a id="支持的参数数据类型_6"></a>

下表列出常用src、dst数据类型组合。其他组合取决于内部重排路径和目标平台；启用scale、shift时，相应Tensor使用F32。

<a name="table1614610477371"></a>

| src数据类型 | dst数据类型 |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s8 | s8 |
| u8 | u8 |

mean、variance、scale和shift的数据类型均为f32，与src、dst的数据类型无关。

**数据排布<a name="section93424011482"></a>**

支持2维至5维 Tensor，输入和输出的数据排布相同，具体如下表所示。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 2维 Tensor | ab | ab |
| 3维 Tensor | abc、acb | abc、acb |
| 4维 Tensor | abcd、acdb | abcd、acdb |
| 5维 Tensor | abcde、acdeb | abcde、acdeb |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo ssInfo{Shape{2}, F32::F32, Layout::A};
    GroupNormalizationLayerFWD gn(srcInfo, ssInfo, 1, srcInfo,
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float src[] = {1, 2, 3, 4};
    float scale[] = {1, 1}, shift[] = {0, 0};
    float mean[1]{}, variance[1]{}, dst[4]{};
    gn.Run(src, dst, scale, shift, mean, variance, true, 1.0e-5f);

    Print("mean", mean);
    Print("variance", variance);
    Print("dst", dst);
    return 0;
}
```

本例分组数为1，统计量覆盖两个通道的四个元素。

##### 固定与动态统计量的反向示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    TensorInfo srcInfo{Shape{1, 2, 2}, F32::F32, Layout::ABC};
    TensorInfo ssInfo{Shape{2}, F32::F32, Layout::A};
    GroupNormalizationLayerFWD gn(srcInfo, ssInfo, 1, srcInfo,
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float src[] = {1, 2, 3, 4};
    float scale[] = {1, 1}, shift[] = {0, 0};
    float mean[1]{}, variance[1]{}, dst[4]{};
    gn.Run(src, dst, scale, shift, mean, variance, true, 1.0e-5f);

    TensorInfo statInfo{Shape{1, 1}, F32::F32, Layout::AB};  // [batch, group]
    GroupNormalizationLayerBWD gnBwd(srcInfo, statInfo, srcInfo, srcInfo,
        ssInfo, ssInfo, NormalizationFlags::USE_GLOBAL_STATS |
        NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float diffDst[] = {1, 1, 1, 1};
    float diffSrc[4]{}, diffScale[2]{}, diffShift[2]{};
    gnBwd.Run(src, mean, variance, diffDst, scale, diffSrc, diffScale, diffShift, 1.0e-5f);

    Print("diffSrc", diffSrc);
    Print("diffScale", diffScale);
    Print("diffShift", diffShift);

    GroupNormalizationLayerBWD dynamicBwd(srcInfo, statInfo, srcInfo, srcInfo,
        ssInfo, ssInfo, NormalizationFlags::USE_SCALE | NormalizationFlags::USE_SHIFT);
    float dynamicDiffSrc[4]{}, dynamicDiffScale[2]{}, dynamicDiffShift[2]{};
    dynamicBwd.Run(src, mean, variance, diffDst, scale, dynamicDiffSrc,
        dynamicDiffScale, dynamicDiffShift, 1.0e-5f);
    Print("dynamicDiffSrc", dynamicDiffSrc);
    Print("dynamicDiffScale", dynamicDiffScale);
    Print("dynamicDiffShift", dynamicDiffShift);
    return 0;
}
```

固定统计量模式将前向统计量视为常数，`diffSrc=diffDst*scale/sqrt(variance+epsilon)`。反向`statInfo`的形状为`[batch, group]`，本例为`[1,1]`，对应前向保存的mean、variance。

动态统计量模式不设置`USE_GLOBAL_STATS`，需计算均值和方差对输入的梯度。

#### SparseGemm

##### 功能描述

**算子功能<a name="section37397211989"></a>**

计算CSR（Compressed Sparse Row，压缩稀疏行）格式的稀疏矩阵与稠密矩阵的乘积。

**算子公式<a name="section16446331789"></a>**

SparseGemm算子用于计算如下形式的矩阵乘法：

$$
C=\alpha A B+\beta C
$$

其中：

- A：稀疏矩阵
- B：稠密矩阵
- C：输出矩阵
- α，β：可选缩放系数

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

**表 1** 支持的参数数据类型<a id="支持的参数数据类型_7"></a>

<a name="table1614610477371"></a>

| A数据类型 | B数据类型 | C数据类型 |
| --- | --- | --- |
| f32 | f32 | f32 |

**数据排布<a name="section43231317346"></a>**

<a name="table14738119132511"></a>

| Tensor维度 | A数据排布 | B数据排布 | C数据排布 |
| --- | --- | --- | --- |
| 2维 | Layout::AB | Layout::AB | Layout::AB |

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    // A = [[1, 0, 2], [0, 3, 0]]，CSR行起点/终点和列索引
    CsrSparseTensorInfo aInfo(Shape{2, 3}, F32::F32, Layout::AB,
        {0, 2}, {2, 3}, {0, 2, 1}, 3);
    TensorInfo bInfo{Shape{3, 2}, F32::F32, Layout::AB};
    TensorInfo cInfo{Shape{2, 2}, F32::F32, Layout::AB};
    SparseGemm spmm(aInfo, bInfo, cInfo);
    float aValues[] = {1, 2, 3};
    float b[] = {1, 2, 3, 4, 5, 6};
    float c[4]{};
    spmm.Run(aValues, b, c, 1.0f, 0.0f);

    Print("c", c);
    // beta=1时，将调用前的C累加到矩阵乘法结果中。
    std::fill(c, c + 4, 1.0f);
    spmm.Run(aValues, b, c, 1.0f, 1.0f);
    Print("cAccumulated", c);
    return 0;
}
```

CSR的`pntrb`、`pntre`、`idx`须与`nnz`及values的存储顺序一致。仅支持2维、F32、`Layout::AB`。

矩阵形状须满足`A=[M,K]`、`B=[K,N]`、`C=[M,N]`，且`nnz>0`。`pntrb`和`pntre`各含M个元素，表示每行非零元素在values、idx中的半开区间；idx和values各含nnz个元素，列索引范围为`[0,K)`。调用方须保证CSR数据及矩阵维度有效，接口未完整校验这些条件。

`beta`非零时，`Run`累加调用前的C缓冲区。本例将`c`初始化为全1矩阵，再以`beta=1`执行累加，打印`cAccumulated`。

#### MultiHead Attention（MHA）

##### 功能描述

**算子功能<a name="section137813644720"></a>**

多头注意力算子（MHA），按头计算Query与Key的缩放点积，叠加可选掩码后执行Softmax，再与Value相乘，沿最后一维拼接各头结果。支持自注意力和交叉注意力，Query与Key序列长度可不同。

默认按Query序列长度选择计算路径：长度为1时使用免打包（no-pack）GEMV，直接读取原生排布的K、V；长度大于1时使用打包（pack）批量GEMM。`MultiHeadAttentionOptions`可指定算法、线程数和GEMV模式。

**算子公式<a name="section1926583913127"></a>**

数学表达式为：

$$
S_{b,h,q,k}
=\mathrm{scale}\sum_{d=0}^{D-1}Q_{b,q,h,d}K_{b,k,h,d}+M_{b,1,1,k}
$$

$$
\begin{aligned}
P_{b,h,q,:} &= \operatorname{softmax}(S_{b,h,q,:}), \\
O_{b,q,h,d} &= \sum_{k=0}^{S_k-1}P_{b,h,q,k}V_{b,k,h,d}.
\end{aligned}
$$

各头输出沿最后一维拼接：$O_{\mathrm{flat}}[b,q,hD+d]=O_{b,q,h,d}$。$M$为可选加性掩码，支持按批次广播；$\mathrm{scale}$通常取$1/\sqrt{D}$。

其中：

- B：批次大小。
- H：注意力头数。
- Sq：Query序列长度。
- Sk：Key、Value序列长度。
- d：每个头的特征数，对应构造参数headDim，公式中记为D。
- hidden：隐藏特征数，hidden = H * d。
- scale：注意力缩放系数，通常取1/sqrt(d)。
- mask：可选加性掩码，在Softmax前叠加至注意力分数。
- Q、K、V、O：输入和输出矩阵，均按行主序存储。

##### 特性范围

**数据类型<a name="section3831134894711"></a>**

<a name="table5676154241615"></a>

| 传播方向 | src / dst数据类型 |
| --- | --- |
| forward | f32 |

> ![icon note](public_sys-resources/icon-note.gif) **说明**
> 仅支持前向（forward）计算。Query、Key、Value、mask和输出的数据类型均为f32。

**数据排布<a name="section93424011482"></a>**

仅支持3维 Tensor和abc排布，输入、输出均按行主序连续存储，不支持维度重排。

<a name="table632335215406"></a>

| Tensor维度 | src数据排布 | dst数据排布 |
| --- | --- | --- |
| 3维 Tensor | abc | abc |

各输入输出Tensor的形状与排布如下。

<a name="table1632314522812"></a>

| 参数 | 形状 | 说明 |
| --- | --- | --- |
| Q | [B, Sq, H*d] | Query，多头以交错方式排列在最后一维 |
| K | [B, Sk, H*d] | Key，多头以交错方式排列在最后一维 |
| V | [B, Sk, H*d] | Value，多头以交错方式排列在最后一维 |
| mask | [B, 1, 1, Sk]或[1, 1, 1, Sk] | 可选加性掩码，为空时不进行掩码 |
| out | [B, Sq, H*d] | 输出，各头结果按最后一维拼接 |

**参数约束<a name="section48721810144817"></a>**

- batch、Sq、Sk、H、d均须大于0，各维度乘积不得溢出。
- Q、K、V、mask和输出仅支持f32，均按行主序连续存储。
- mask在头维度和Query序列维度广播。`maskBatchBroadcast`指定批次维度的掩码形式：逐批为`[B, 1, 1, Sk]`，全批共享为`[1, 1, 1, Sk]`。
- K、V使用同一交错缓冲区`[B, Sk, 2*H*d]`时，须设置`MultiHeadAttentionOptions::kvMerged`。每行前`H*d`列存储Key，后`H*d`列存储Value，行跨距为`2*H*d`。
- 显式工作空间需至少包含`GetWorkspaceSize()`字节；未传入工作空间时，算子内部申请并释放。
- 构造算子和调用`Run`的线程SVE向量长度须一致，否则接口返回错误。
- 注意力分数某行包含NaN时，该行Softmax结果均为NaN；全为负无穷时结果均为0；包含正无穷时，正无穷对应位置均分概率。

##### 使用示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    const SizeType batch = 1, seqQ = 1, seqK = 2, heads = 1, headDim = 2;
    MultiHeadAttention mha(batch, seqQ, seqK, heads, headDim, 1.0f);
    float q[] = {1, 0};
    float k[] = {1, 0, 0, 1};
    float v[] = {10, 0, 0, 20};
    float out[2]{};
    mha.Run(q, k, v, nullptr, out);

    Print("out", out);
    return 0;
}
```

本例注意力分数为`[1, 0]`，Softmax概率约为`[0.7310586, 0.2689414]`。Q、K、V和out须为`[B, S, H*d]`形状的F32行主序连续缓冲区。

##### mask、显式workspace与no-pack路径示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    const SizeType batch = 1, seqQ = 1, seqK = 2, heads = 1, headDim = 2;
    MultiHeadAttention mha(batch, seqQ, seqK, heads, headDim, 1.0f);
    float q[] = {1, 0};
    float k[] = {1, 0, 0, 1};
    float v[] = {10, 0, 0, 20};
    float out[2]{};
    mha.Run(q, k, v, nullptr, out);

    MultiHeadAttentionOptions options;
    options.algorithm = AttentionAlgorithm::CLASSIC_NO_PACK;
    options.interleaved_gemv = AttentionGemvMode::ALL;
    MultiHeadAttention maskedMha(1, 1, 2, 1, 2, 1.0f, true, options);
    float mask[] = {0.0f, -1.0e30f};  // [1, 1, 1, Sk]，屏蔽第二个key
    std::vector<float> workspace(
        (maskedMha.GetWorkspaceSize() + sizeof(float) - 1) / sizeof(float));
    float maskedOut[2]{};
    maskedMha.Run(q, k, v, mask, maskedOut, workspace.data());

    Print("maskedOut", maskedOut);
    return 0;
}
```

`maskBatchBroadcast=true`使用共享掩码`[1,1,1,Sk]`。`CLASSIC_NO_PACK`直接读取`[B,S,H*d]`排布的K、V。工作空间需至少包含`GetWorkspaceSize()`字节，分配float数组时须向上取整。

##### 多头、pack路径与合并K/V示例

```cpp
#include "kdnn.hpp"
#include <algorithm>
#include <array>
#include <cfenv>
#include <cmath>
#include <cstdint>
#include <iomanip>
#include <iostream>
#include <vector>

using namespace KDNN;
using F32 = Element::TypeT;

template <typename T>
void Print(const char *name, const T *values, std::size_t count)
{
    std::cout << name << "=[";
    for (std::size_t i = 0; i < count; ++i) {
        if (i != 0) std::cout << ", ";
        std::cout << +values[i];
    }
    std::cout << "]\n";
}

template <typename T, std::size_t N>
void Print(const char *name, const T (&values)[N])
{
    Print(name, values, N);
}

int main()
{
    std::cout << std::fixed << std::setprecision(6);
    MultiHeadAttentionOptions packedOptions;
    packedOptions.algorithm = AttentionAlgorithm::CLASSIC;
    packedOptions.kvMerged = true;
    MultiHeadAttention packedMha(1, 2, 2, 2, 1, 1.0f, false, packedOptions);
    float packedQ[] = {0, 0, 0, 0};  // [B=1, Sq=2, H*d=2]
    // 每行先放K的两个head，再放V的两个head。
    float mergedKv[] = {0, 0, 1, 10, 0, 0, 3, 30};  // [1, 2, 4]
    float packedOut[4]{};
    packedMha.Run(packedQ, mergedKv, mergedKv + 2, nullptr, packedOut);

    Print("packedOut", packedOut);
    return 0;
}
```

各头的两个注意力分数均为0，概率均为0.5，每个Query得到Value的平均值。合并K、V时仍需传入两个指针，Value指针为缓冲区首址加`H*d`。

`AttentionAlgorithm`支持`AUTO`、`CLASSIC`和`CLASSIC_NO_PACK`。`AttentionGemvMode`支持`OFF`、`QK`、`PV`和`ALL`，仅控制no-pack路径。`numThreads`指定no-pack外层工作线程数，0表示1个线程。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | 第一次正式发布。 |
