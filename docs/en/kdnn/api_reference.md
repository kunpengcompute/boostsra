# API Reference

<!-- md-trans-meta sourceCommit=9d81a8d46ee090c5c20f76399a1388fa8d852f65 translatedAt=2026-12-17T08:58:34.403Z pushedAt=2026-12-17T11:07:09.483Z -->

This document describes the operators supported by KDNN and provides detailed instructions, for developers who need to understand the types and functions of KDNN operators.

## KDNN Operators

### Operator Range

**Table 1** lists the operators available in KDNN.

**Table 1** Operators available in KDNN<a id="operators-available-in-kdnn"></a>

<a name="zh-cn_topic_0000001831166845_zh-cn_topic_0000001135499637_table2979mcpsimp"></a>

| Operator | Description |
| --- | --- |
| Eltwise | Element-wise operator. |
| Layer Normalization | Layer normalization operator. |
| Inner Product | Matrix inner product operator. |
| Softmax | Softmax normalization operator. |
| Sum | Sum operator. |
| Matmul | Matrix multiplication operator. |
| Convolution | Convolution operator. |
| Deconvolution | Deconvolution operator. |
| Concat | Concatenation operator. |
| Resampling | Resampling operator. |
| Shuffle | Data shuffling operator. |
| Reorder | Data reordering operator. |
| Pool | Pooling operator. |
| Batch Normalization (bnormal) | Batch normalization operator. |
| Local Response Normalization (lrn) | Local response normalization operator. |
| Reduction | Reduction operator. |
| PReLU | Parametric rectified linear unit operator. |
| Binary | Binary tensor operator. |
| RNN | Recurrent neural network operator. |
| Group Normalization | Group normalization operator. |
| SparseGemm | Sparse matrix multiplication operator. |
| MultiHeadAttention | Multi-head attention operator. |

### Operator Description

#### Eltwise

##### Function Description

**Function<a name="section125193763216"></a>**

Performs operations of the same type on each element in a tensor, including abs, exp, and log.

**Formula<a name="section18781135743213"></a>**

$$
\mathrm{dst}_{i_1,i_2,i_3}=\operatorname{Operation}\!\left(\mathrm{src}_{i_1,i_2,i_3}\right)
$$

[**Table 1** Operation types](#operation-types) describes the operations supported by the Eltwise operator.

> **NOTE:** `*_DST` is a backward operator that computes gradients using the forward output. `LOGISTIC_DST` corresponds to the forward output of Sigmoid.

**Table 1** KDNN ActivationFunction operators and calculation formulas<a id="operation-types"></a>

In the table, `s` indicates an input element, `d` indicates the forward output, `dd` indicates `diff_dst`, and `ds` indicates `diff_src`; `alpha` and `beta` are constructor parameters. For `*_DST` backward operators, `s` indicates the forward output.

| Operator | Direction | Formula |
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
| ROUND | Forward | $\displaystyle d=\operatorname{nearbyint}(s)$, rounded according to the current floating-point rounding mode; in the default mode, a value exactly halfway between two integers is rounded to the nearest even integer. |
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

`ROUND` supports forward only. The backward boundary conditions of `CLIP` and `CLIP_V2` differ; for details, see the calculation formulas in the table.

**Table 2** Formula parameters<a id="formula-parameter-description"></a>

<a name="table1694791217544"></a>

| Parameter | Description |
| --- | --- |
| s | Element in the src tensor |
| d | Element in the dst tensor |
| ds | Element in the diff_src tensor |
| dd | Element in the diff_dst tensor |
| α, β | Input parameters α and β of the constant floating-point type |

##### Feature Scope

**Propagation Directions and Data Types<a name="section11288115412389"></a>**

Forward inputs support `F32/F16/BF16`; `RELU` and `LINEAR` also support `S32/S8/U8`. The forward input and output must have the same data layout and matching shapes, and the output buffer must be able to hold all output elements. For backward calculation, `src`, `diff_dst`, and `diff_src` must have the same TensorInfo, with the element type `F32/F16/BF16`.

`CLIP/CLIP_V2/CLIP_V2_DST` require `alpha<=beta`; `SRELU` forward requires `alpha!=0`; `ELU_DST/RELU_DST` backward requires `alpha>=0`. For the propagation direction of each operator, see the `ActivationFunction` table. `ROUND` rounds according to the current floating-point rounding mode, using the round-to-nearest-even rule by default, which differs from the half-integer rule of `std::round`.

**Dimensions and Data Layout<a name="section176701873395"></a>**

One to five dimensions are supported. The following data layout formats are supported.

**Table 3** Mapping between each tensor dimension and parameter data layout<a id="tensor-dimensions-and-data-layouts"></a>

<a name="table14532145619237"></a>

| Tensor Dimension | Input Tensor (src) Data Layout | Output Tensor (dst) Data Layout |
| --- | --- | --- |
| 1D | dnnl_a | dnnl_a |
| 2D | dnnl_ab | dnnl_ab |
| 3D | dnnl_abc | dnnl_abc |
| 4D | dnnl_abcd | dnnl_abcd |
| 5D | dnnl_abcde | dnnl_abcde |

##### Example

The following example demonstrates the forward and backward calculations of `RELU`.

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

Backward example:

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

The third parameter of `ActivationLayerBWD::Run` is the forward input `src`. When a `*_DST` operator is used, pass the corresponding forward output.

The following example covers all forward algorithms and their corresponding normal backward algorithms. The backward input gradient is `diff_dst=1`; `ROUND` uses the round-to-nearest-even mode.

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

The `CLIP` and `CLIP_V2` examples use the upper bound `x=beta` to demonstrate the difference in their backward boundaries.

The following example demonstrates seven backward operators that compute gradients using the forward output:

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

##### Function Description

**Function<a name="section15421327113911"></a>**

Performs layer normalization.

**Formula<a name="section36451039203911"></a>**

$\sigma^2$ indicates the variance, corresponding to the `variance` buffer of the API; $\varepsilon$ corresponds to `epsilon`. The 3D layer normalization calculation formula is as follows:

$$
\mathrm{dst}(t,n,c)=\gamma(c)\frac{\mathrm{src}(t,n,c)-\mu(t,n)}{\sqrt{\sigma^2(t,n)+\varepsilon}}+\beta(c)
$$

The mean and variance can be calculated at run time or provided by the user. To calculate the two values at run time, use the following formulas:

$$
\mu(t,n)=\frac{1}{C}\sum_{c=0}^{C-1}\mathrm{src}(t,n,c)
$$

$$
\sigma^2(t,n)=\frac{1}{C}\sum_{c=0}^{C-1}\left(\mathrm{src}(t,n,c)-\mu(t,n)\right)^2
$$

When `NormalizationFlags::RMS_NORM` is set, the mean is not subtracted, and the mean square value of the elements in the last dimension is stored in the `variance` buffer. The calculation formula is as follows:

$$
\begin{aligned}
\mathrm{mean\_square}(t,n)&=\frac{1}{C}\sum_{c=0}^{C-1}\mathrm{src}(t,n,c)^2,\\
\mathrm{dst}(t,n,c)&=\gamma(c)\frac{\mathrm{src}(t,n,c)}{\sqrt{\mathrm{mean\_square}(t,n)+\varepsilon}}+\beta(c).
\end{aligned}
$$

When `USE_SCALE` or `USE_SHIFT` is not enabled, `gamma=1` or `beta=0` is used, respectively.

**Table 1** Formula parameters<a id="formula-parameter-description-1"></a>

<a name="table153896413116"></a>

| Parameter | Description |
| --- | --- |
| $\gamma(c)$ | Scale |
| $\beta(c)$ | Shift |
| $\mu(t,n)$ | Mean |
| $\sigma^2(t,n)$ | Variance, corresponding to `variance` |
| $\varepsilon$ | Constant used to improve numerical stability |

##### Feature Scope

**Data Types<a name="section167325623911"></a>**

**Table 2** Parameter data types<a id="parameter-data-types"></a>

<a name="table1358756175219"></a>

| Input Data (src) Type | Output Data (dst) Type | Scale and Shift Data Type |
| --- | --- | --- |
| f32 | f32 | f32 |
| f16 | f16 | f16 |
| bf16 | bf16 | bf16 |

**Propagation Directions and Flags<a name="section1497568406"></a>**

<a name="table1037018478586"></a>

| Flag | Propagation Direction |
| --- | --- |
| `NormalizationFlags::NONE` | Forward and backward; the forward pass computes statistics, and the backward pass includes the gradient of the input with respect to the statistics. |
| `NormalizationFlags::USE_GLOBAL_STATS` | Forward and backward; uses fixed statistics provided by the caller. |
| `NormalizationFlags::USE_SCALE` | Forward and backward; enables scale, and the backward pass can output diffScale. |
| `NormalizationFlags::USE_SHIFT` | Forward and backward; enables shift, and the backward pass can output diffShift. |
| `NormalizationFlags::RMS_NORM` | Forward and backward; normalizes using the mean square value and can be combined with the scale/shift and fixed statistics flags. |

The preceding flags can be combined bitwise. LayerNorm forward does not support `FUSE_NORM_RELU`. The `mean` and `variance` buffers use F32; RMSNorm does not require `mean`.

The shape of the statistics tensor is the shape of the input tensor without its last dimension. The TensorInfo of scale/shift is 1D, and its length equals the last dimension length of the input tensor.

**Data Layout<a name="section6836517164016"></a>**

**Table 3** Mapping between each tensor dimension and parameter data layout<a id="tensor-dimensions-and-data-layouts-1"></a>

<a name="table76841024172615"></a>

| Tensor Dimension | Input Tensor (src) Data Layout | Output Tensor (dst) Data Layout | Tensor Data Layout for Mean and Variance |
| --- | --- | --- | --- |
| 2D | dnnl_ab | dnnl_ab | dnnl_a |
| 3D | dnnl_abc | dnnl_abc | dnnl_ab |
| 4D | dnnl_abcd | dnnl_abcd | dnnl_abc |
| 5D | dnnl_abcde | dnnl_abcde | dnnl_abcd |

##### Example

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

Backward example:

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

The backward calculation uses the `mean` and `variance` saved in the forward pass. In this example, each feature contains only one sample, and `diffScale[c]=diffDst[c]*(x[c]-mean)/sqrt(variance+epsilon)`.

RMSNorm example:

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

RMSNorm saves the mean square value through the buffer corresponding to the `variance` parameter.

#### Inner Product

##### Function Description

**Function<a name="section6472163313418"></a>**

Calculates the matrix inner product.

**Formula<a name="section102471449419"></a>**

In a 2D case, the formula for calculating the matrix inner product is as follows:

$$
\begin{aligned}\mathrm{dst}_{n,oc}={}&\alpha\sum_{i=0}^{ic-1}\mathrm{src}_{n,i}\,\mathrm{weights}_{oc,i}\\&+\beta\,\mathrm{dst}^{\mathrm{old}}_{n,oc}+\mathrm{bias}_{oc}\end{aligned}
$$

High-dimensional tensors are flattened into 2D tensors before calculation. `bias` can be empty, or it can be broadcast to the `M×N` output in 1D or 2D form. The default values of the `Run` parameters `alpha` and `beta` are 1 and 0, respectively.

The input and weight tensors must have the same number of dimensions, and the sizes of all dimensions except the first must be the same; the output tensor is 2D.

**Table 1** Formula parameters<a id="formula-parameter-description-2"></a>

<a name="table874017480398"></a>

| Parameter | Description |
| --- | --- |
| n | Batch size |
| ic | Number of input channels |
| oc | Number of output channels |
| src | Input tensor |
| weights | Weight tensor |
| bias | Bias tensor |
| dst | Output result tensor |

##### Feature Scope

**Propagation Directions<a name="section1069176124217"></a>**

<a name="table1726295173415"></a>

| Propagation Direction | Specific Category |
| --- | --- |
| Forward | dnnl_forward_training dnnl_forward_inference |
| Backward | dnnl_backward_data dnnl_backward_weights |

**Data Types<a name="section1827218164216"></a>**

**Table 2** Parameter data types of the forward direction<a id="parameter-data-types-for-forward-propagation"></a>

<a name="table1663935671"></a>

| Input Data (src) Type | Weight Data Type | Output Data (dst) Type | Bias Data Type |
| --- | --- | --- | --- |
| f32 | f32 | f32 | f32/none |
| f16 | f16 | f16 | f16/none |
| bf16 | bf16 | bf16 | bf16/none |
| f16 | f16 | f32 | f32/none |
| bf16 | bf16 | f32 | f32/none |

**Table 3** Parameter data types of the backward direction (dnnl\_backward\_data category)<a id="parameter-data-types-for-backward-propagation-dnnl-backward-data-category"></a>

<a name="table255719316915"></a>

| diff_src Data Type | Weight Data Type | diff_dst Data Type |
| --- | --- | --- |
| f32 | f32 | f32 |
| f16 | f16 | f16 |
| bf16 | bf16 | bf16 |
| f32 | f16 | f16 |
| f32 | bf16 | bf16 |

**Table 4** Parameter data types of the backward direction (dnnl\_backward\_weights category)<a id="parameter-data-types-for-backward-propagation-dnnl-backward-weights-category"></a>

<a name="table1918318514109"></a>

| src Data Type | diff_weight Data Type | diff_dst Data Type | diff_bias Data Type |
| --- | --- | --- | --- |
| f32 | f32 | f32 | f32/none |
| f16 | f16 | f16 | f16/none |
| bf16 | bf16 | bf16 | bf16/none |
| f16 | f32 | f16 | f32/none |
| bf16 | f32 | bf16 | f32/none |

##### Example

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
    float wei[] = {3, 4, 5, 6}; // Two output channels, two weights per channel
    float bias[] = {1, -1};
    float dst[2]{};
    ip.Run(src, wei, dst, bias);

    Print("dst", dst);
    return 0;
}
```

This example computes the inner product of the input and each group of weights and then adds the bias, obtaining `[1*3+2*4+1, 1*5+2*6-1]`.

Backward data and weight calculation example:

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

##### Function Description

**Function<a name="section11946533134215"></a>**

Computes Softmax along the specified dimension. `AlgorithmKind::LOGSOFTMAX` is used to compute the log Softmax along the same dimension.

The input and output tensors must have the same shape. The calculation dimension is specified by `axis`.

**Formula<a name="section11971945184214"></a>**

$$
\mathrm{dst}_{ou,c,in}=\frac{\exp\!\left(\mathrm{src}_{ou,c,in}-\nu_{ou,in}\right)}{\sum_{ic}\exp\!\left(\mathrm{src}_{ou,ic,in}-\nu_{ou,in}\right)}
$$

where $\nu_{ou,in}=\max_{ic}\mathrm{src}_{ou,ic,in}$. When `LOGSOFTMAX` is used, the output is:

$$
\mathrm{dst}_{ou,c,in}=\mathrm{src}_{ou,c,in}-\nu_{ou,in}-\log\!\left[\sum_{ic}\exp\!\left(\mathrm{src}_{ou,ic,in}-\nu_{ou,in}\right)\right]
$$

**Table 1** Formula parameters<a id="formula-parameter-description-3"></a>

<a name="table874017480398"></a>

| Parameter | Description |
| --- | --- |
| src | Input tensor |
| dst | Output tensor |
| c | Dimension of the softmax operation |
| `ou` | The outermost dimension |
| `in` | The innermost dimension |
| $\nu$ (`nu`) | Numerical stability term, which takes the maximum value of elements along the normalization dimension: $\nu_{ou,in}=\max_{ic}\mathrm{src}_{ou,ic,in}$ |

##### Feature Scope

**Propagation Directions<a name="section94017124310"></a>**

<a name="table1726295173415"></a>

| Propagation Direction | Specific Category |
| --- | --- |
| Forward | dnnl_forward_training dnnl_forward_inference |
| Backward | dnnl_backward_data |

**Data Types<a name="section11633511144316"></a>**

**Table 2** Parameter data types<a id="parameter-data-types-1"></a>

<a name="table1358756175219"></a>

| Input Data (src) Type | Output Data (dst) Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**Dimensions and Data Layout<a name="section4649428124313"></a>**

**Table 3** Mapping between each tensor dimension and parameter data layout<a id="tensor-dimensions-and-data-layouts-2"></a>

<a name="table76841024172615"></a>

| Tensor Dimension | Input Tensor (src) Data Layout | Output Tensor (dst) Data Layout |
| --- | --- | --- |
| 1D | dnnl_a | dnnl_a |
| 2D | dnnl_ab | dnnl_ab |
| 3D | dnnl_abc | dnnl_abc |
| 4D | dnnl_abcd | dnnl_abcd |
| 5D | dnnl_abcde | dnnl_abcde |

##### Example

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

The sum of the output elements is approximately 1. When computing log probabilities, use `AlgorithmKind::LOGSOFTMAX`.

Softmax backward example:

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

The sum of the input gradients is approximately 0.

Log Softmax forward and backward use the same TensorInfo and `axis`; the backward calculation must receive the forward log output. The example is as follows:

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

The backward calculation formula is $\mathrm{d}x_i=\mathrm{d}y_i-\exp(\mathrm{logDst}_i)\sum_j\mathrm{d}y_j$.

#### Sum

##### Function Description

**Function<a name="section723948114314"></a>**

Computes the weighted sum of N tensors.

**Formula<a name="section14477516144410"></a>**

$$
\mathrm{dst}(x)=\sum_{i=1}^{N}\mathrm{scale}_i\,\mathrm{src}_i(x)
$$

**Table 1** Formula parameters<a id="formula-parameter-description-4"></a>

<a name="table874017480398"></a>

| Parameter | Description |
| --- | --- |
| src | Input tensor |
| dst | Output tensor |
| scales | Scaling coefficient |

##### Feature Scope

**Data Types<a name="section26421029114411"></a>**

**Table 2** Parameter data types<a id="parameter-data-types-2"></a>

<a name="table14307184310369"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**Data Layout<a name="section1449134044414"></a>**

The KDNN Sum operator supports the following data layout:

- 1D to 5D tensors are supported.
- The N input tensors and the output tensor must have the same shape. For supported mixed data type or layout combinations, the data is first converted to F32 in the output layout, then summed, and finally converted to the output type. The following table lists common layouts with identical input and output layouts.

**Table 3** Mapping between each tensor dimension and parameter data layout<a id="tensor-dimensions-and-data-layouts-3"></a>

<a name="table868914794012"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 1D | dnnl_a | dnnl_a |
| 2D | dnnl_ab | dnnl_ab |
| 3D | dnnl_abc | dnnl_abc |
| 3D | dnnl_acb | dnnl_acb |
| 4D | dnnl_abcd | dnnl_abcd |
| 4D | dnnl_acdb | dnnl_acdb |
| 5D | dnnl_abcde | dnnl_abcde |
| 5D | dnnl_acdeb | dnnl_acdeb |

##### Example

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

Only the forward `SumLayer::Run` interface is provided. Backward propagation is handled by the upper-layer framework, which computes and accumulates gradients for each input according to its `scale`.

#### Matmul

##### Function Description

**Function<a name="section559511016456"></a>**

Performs matrix multiplication.

**Formula<a name="section1277182184518"></a>**

2D tensor:

$$
\begin{aligned}\mathrm{dst}_{m,n}={}&\alpha\sum_{k=0}^{K-1}\mathrm{src}_{m,k}\,\mathrm{weights}_{k,n}\\&+\beta\,\mathrm{dst}^{\mathrm{old}}_{m,n}+\mathrm{bias}_{m,n}\end{aligned}
$$

High-dimensional tensor:

$$
\begin{aligned}\mathrm{dst}_{\mathbf b,m,n}={}&\alpha\sum_{k=0}^{K-1}\mathrm{src}_{\mathbf b_{\mathrm{src}},m,k}\,\mathrm{weights}_{\mathbf b_{\mathrm{weights}},k,n}\\&+\beta\,\mathrm{dst}^{\mathrm{old}}_{\mathbf b,m,n}+\mathrm{bias}_{\mathbf b_{\mathrm{bias}},m,n}\end{aligned}
$$

`src`, `weights`, `dst`, and non-empty `bias` must have the same number of dimensions. Broadcasting is supported when the batch dimension or bias dimension length is 1; in the formula, `b_src`, `b_weights`, and `b_bias` take 0 on broadcast axes. `bias` can be omitted, and the default values of `alpha` and `beta` are 1 and 0, respectively.

**Table 1** Formula parameters<a id="formula-parameter-description-5"></a>

<a name="table76401552018"></a>

| Parameter | Description |
| --- | --- |
| src | Input tensor |
| weights | Weight tensor |
| bias | Bias tensor |
| dst | Output result tensor |
| m, n, k | Numbers of rows and columns of the matrices to be computed: matrix A (`m` rows, `k` columns), matrix B (`k` rows, `n` columns), and output matrix C (`m` rows, `n` columns). |

##### Feature Scope

**Data Types<a name="section1022013433455"></a>**

**Table 2** Parameter data types<a id="parameter-data-types-3"></a>

<a name="table18153134152317"></a>

| src Data Type | Weight Data Type | dst Data Type | Bias Data Type |
| --- | --- | --- | --- |
| f32 | f32 | f32 | f32 |
| f16 | f16 | f16 | f16 |
| bf16 | bf16 | bf16 | bf16 |
| f16 | f16 | f32 | f32/f16 |
| bf16 | bf16 | f32 | bf16/f32 |

**Data Layout<a name="section1598135114456"></a>**

**Table 3** Mapping between each tensor dimension and parameter data layout<a id="tensor-dimensions-and-data-layouts-4"></a>

<a name="table14738119132511"></a>

| Tensor Dimension | src Data Layout | Weight Data Layout | dst Data Layout |
| --- | --- | --- | --- |
| 2D | dnnl_ab/dnnl_ba | dnnl_ab/dnnl_ba | dnnl_ab/dnnl_ba |
| 3D | dnnl_abc/dnnl_acb | dnnl_abc/dnnl_acb | dnnl_abc/dnnl_acb |
| 4D | dnnl_abcd/dnnl_abdc | dnnl_abcd/dnnl_abdc | dnnl_abcd/dnnl_abdc |
| 5D | dnnl_abcde/dnnl_abced | dnnl_abcde/dnnl_abced | dnnl_abcde/dnnl_abced |

##### Example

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

Broadcasting is supported when the batch dimension length is 1. When bias is enabled, use the constructor with `biasInfo`.

`alpha`/`beta` accumulation example:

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

This example computes `2 * (a*b) + 0.5 * cWithBeta_old`, where `cWithBeta_old` is the content of the output buffer before the call.

##### Batch and Bias Broadcasting Example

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

The shape of `batchC` is `[2,1,1]`. Both batches share B and the bias. B and A must have the same number of dimensions; when a 2D B is used for a 3D A, a batch dimension of length 1 must be added.

`Gemm` post-processing supports only a single SUM or RELU, and concatenation is not supported. When SUM is used, `Run::beta` must be 0. A RELU example is as follows:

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

##### Function Description

**Function<a name="section1123344184614"></a>**

Performs convolution.

**Formula<a name="section17199318134615"></a>**

General 2D convolution calculation formula:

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

The summation includes only elements within the valid input range, and padding positions are filled with zero.

The weight shape of a normal convolution is `[OC, IC, spatial...]`. A grouped convolution adds an outermost group dimension, and the weight shape is `[G, OC/G, IC/G, spatial...]`; each output channel accumulates only the input channels of its own group, and both the number of input channels and the number of output channels must be divisible by `G`. `Shape` supports up to 5 dimensions; explicit grouped weights apply to 1D or 2D spatial convolutions.

**Table 1** Parameter description<a id="parameter-description"></a>

<a name="table1956102174310"></a>

| Parameter | Depth | Height | Width | Comment |
| --- | --- | --- | --- | --- |
| Padding: Front, top and left | PDL | PHL | PWL | padding_l indicates the left-side padding of the corresponding vector. |
| Padding: Back, bottom and right | PDR | PHR | PWR | padding_r indicates the right-side padding of the corresponding vector. |
| Stride | SD | SH | SW | Stride, which can be set to 1 for continuous convolution. |
| Dilation | DD | DH | DW | Dilation value, which can be set to 0 for non-dilated convolution. |
| src | - | - | - | Input tensor |
| weights | - | - | - | Weight tensor |
| bias | - | - | - | Bias tensor |
| dst | - | - | - | Output result tensor |
| ic | - | - | - | Input channel |
| oc | - | - | - | Output channel |
| oh | - | - | - | Output height |
| ow | - | - | - | Output width |
| kw | - | - | - | Kernel width |
| kh | - | - | - | Kernel height |

##### Feature Scope

**Propagation Directions and Data Types<a name="section178171731134613"></a>**

Common floating-point data type combinations are listed in the following table. The forward JIT path also supports the integer type combinations `S8:S8 -> S8/U8/S32/F32` and `U8:S8 -> S8/U8/S32/F32`; the specific support range is subject to `ValidateInput` and the target processor instruction set.

**Table 2** Parameter data types of the forward direction<a id="parameter-data-types-for-forward-propagation-1"></a>

<a name="table18195141313124"></a>

| Propagation Direction | src Data Type | Weight Data Type | dst Data Type | Bias Data Type |
| --- | --- | --- | --- | --- |
| dnnl_forward_training dnnl_forward_inference | f32 | f32 | f32 | f32 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f16 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | bf16 | bf16 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f32 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | f32 | bf16 |

**Table 3** Parameter data types of the backward direction (dnnl\_backward\_data category)<a id="parameter-data-types-for-backward-propagation-dnnl-backward-data-category-1"></a>

<a name="table4183181815130"></a>

| Propagation Direction | diff_src Data Type | Weight Data Type | diff_dst Data Type |
| --- | --- | --- | --- |
| dnnl_backward_data | f32 | f32 | f32 |
| dnnl_backward_data | f16 | f16 | f16 |
| dnnl_backward_data | bf16 | bf16 | bf16 |
| dnnl_backward_data | f32 | f16 | f16 |
| dnnl_backward_data | f32 | bf16 | bf16 |

**Table 4** Parameter data types of the backward direction (dnnl\_backward\_weights category)<a id="parameter-data-types-for-backward-propagation-dnnl-backward-weights-category-1"></a>

<a name="table394771041417"></a>

| Propagation Direction | src Data Type | diff_weight Data Type | diff_dst Data Type | diff_bias Data Type |
| --- | --- | --- | --- | --- |
| dnnl_backward_weights | f32 | f32 | f32 | f32 |
| dnnl_backward_weights | f16 | f16 | f16 | f16 |
| dnnl_backward_weights | bf16 | bf16 | bf16 | bf16 |
| dnnl_backward_weights | f16 | f32 | f16 | f16 |
| dnnl_backward_weights | bf16 | f32 | bf16 | bf16 |

**Data Layout<a name="section741514919466"></a>**

1D, 2D, and 3D spatial convolutions are supported, corresponding to 3D, 4D, and 5D tensors, respectively. The supported data layout combinations for `src`, `weights`, and `dst` are as follows:

<a name="table14121197159"></a>

| Tensor Dimension | src Data Layout | Weight Data Layout | dst Data Layout |
| --- | --- | --- | --- |
| 3D | abc | abc | abc |
| 4D | dnnl_abcd | dnnl_abcd | dnnl_abcd |
| 5D | abcde | abcde | abcde |

**Parameter Constraints<a name="section3985027470"></a>**

<a name="table67011851162017"></a>

| Propagation Direction | Variable Name | Variable Description | Constraint | Remarks |
| --- | --- | --- | --- | --- |
| dnnl_forward_training dnnl_forward_inference | mb | batch | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | ic | input channel | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | ih | input height | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | iw | input width | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | oc | output channel | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | kh | kernel height | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | kw | kernel width | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | oh | output height | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | ow | output width | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | sh | height-wise stride | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | sw | width-wise stride | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | dh | height-wise dilation | >=0 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | dw | width-wise dilation | >=0 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | ph | height padding | >=0 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | pw | width padding | >=0 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_forward_training dnnl_forward_inference | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | mb | batch | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | ic | input channel | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | ih | input height | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | iw | input width | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | oc | output channel | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | kh | kernel height | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | kw | kernel width | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | oh | output height | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | ow | output width | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | sh | height-wise stride | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | sw | width-wise stride | >=1 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | dh | height-wise dilation | >=0 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | dw | width-wise dilation | >=0 | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
| dnnl_backward_data | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | oh and ow can be omitted and automatically derived by benchdnn, or set by the user, but must satisfy the following relations: `oh=floor((ih-DKH+ph_l+ph_r)/sh)+1; ow=floor((iw-DKW+pw_l+pw_r)/sw)+1`, where [] indicates rounding down. |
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

##### Example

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

When calculating the output spatial size, the effective kernel size is `1+(k-1)*(dilation+1)`. `dilation=0` indicates no dilation.

##### Backward Data and Weight Example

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

This example uses a 1×1 convolution kernel with a stride of 1 and no padding to calculate the gradients of the input, weights, and bias respectively.

##### Stride, Padding, Dilation, and Grouping Example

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

The effective convolution kernel width of the dilated convolution is 3, the stride is 2, and each side is padded by 1. The two groups of the grouped convolution compute `3*2` and `5*4` respectively.

#### Deconvolution

##### Function Description

**Function<a name="section137813644720"></a>**

Performs deconvolution. Both forward and backward directions are supported.

**Formula<a name="section_deconvolution_formula"></a>**

Deconvolution accumulates the contribution of each input element to the output. The calculation formula is as follows:

$$
Y_{n,o,h_o,w_o}
= b_o + \sum_{\substack{i,h_i,w_i,k_h,k_w \\ h_o=h_i s_h-p_{h,l}+k_h(d_h+1) \\ w_o=w_i s_w-p_{w,l}+k_w(d_w+1)}}
X_{n,i,h_i,w_i}\,W_{o,i,k_h,k_w}.
$$

The summation includes only elements mapped to valid output positions, and padding areas do not participate in the calculation.

The output size is:

$$
H_o = (H_i-1)s_h + (K_h-1)(d_h+1) - p_{h,l} - p_{h,r} + 1.
$$

$$
W_o = (W_i-1)s_w + (K_w-1)(d_w+1) - p_{w,l} - p_{w,r} + 1.
$$

`dilation=0` indicates no dilation.

The weight shape of a normal deconvolution is `[OC, IC, spatial...]`; the weight shape of a grouped deconvolution is `[G, OC/G, IC/G, spatial...]`, and both the number of input channels and the number of output channels must be divisible by `G`. `Shape` supports up to 5 dimensions; grouped deconvolution weights apply to 1D or 2D spatial deconvolutions.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

Common floating-point data type combinations are listed in the following table. The forward integer path also supports the type combinations `S8:S8 -> S8/U8/S32/F32` and `U8:S8 -> S8/U8/S32/F32`; the specific support range is subject to `ValidateInput` and the target processor instruction set.

**Table 1** Parameter data types of the forward direction<a id="parameter-data-types-for-forward-propagation-2"></a>

<a name="table1614610477371"></a>

| Propagation Direction | src Data Type | Weight Data Type | dst Data Type | Bias Data Type |
| --- | --- | --- | --- | --- |
| dnnl_forward_training dnnl_forward_inference | f32 | f32 | f32 | f32 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f16 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | bf16 | bf16 |
| dnnl_forward_training dnnl_forward_inference | f16 | f16 | f32 | f16 |
| dnnl_forward_training dnnl_forward_inference | bf16 | bf16 | f32 | bf16 |

**Table 2** Parameter data types of the backward direction (dnnl\_backward\_data category)<a id="parameter-data-types-for-backward-propagation-dnnl-backward-data-category-2"></a>

<a name="table16321114123915"></a>

| Propagation Direction | diff_src Data Type | Weight Data Type | diff_dst Data Type |
| --- | --- | --- | --- |
| dnnl_backward_data | f32 | f32 | f32 |
| dnnl_backward_data | f16 | f16 | f16 |
| dnnl_backward_data | bf16 | bf16 | bf16 |
| dnnl_backward_data | f32 | f16 | f16 |
| dnnl_backward_data | f32 | bf16 | bf16 |

**Table 3** Parameter data types of the backward direction (dnnl\_backward\_weights category)<a id="parameter-data-types-for-backward-propagation-dnnl-backward-weights-category-2"></a>

<a name="table111942116402"></a>

| Propagation Direction | src Data Type | diff_weight Data Type | diff_dst Data Type | diff_bias Data Type |
| --- | --- | --- | --- | --- |
| dnnl_backward_weights | f32 | f32 | f32 | f32 |
| dnnl_backward_weights | f16 | f16 | f16 | f16 |
| dnnl_backward_weights | bf16 | bf16 | bf16 | bf16 |
| dnnl_backward_weights | f16 | f32 | f16 | f16 |
| dnnl_backward_weights | bf16 | f32 | bf16 | bf16 |

**Data Layout<a name="section93424011482"></a>**

1D, 2D, and 3D spatial deconvolutions are supported, corresponding to 3D, 4D, and 5D tensors, respectively. The supported data layout combinations for `src`, `weights`, and `dst` are as follows:

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | Weight Data Layout | dst Data Layout |
| --- | --- | --- | --- |
| 3D | abc | abc | abc |
| 4D | abcd | abcd | abcd |
| 5D | abcde | abcde | abcde |

**Parameter Constraints<a name="section48721810144817"></a>**

<a name="table97546108427"></a>

| Propagation Direction | Variable Name | Variable Description | Constraint | Remarks |
| --- | --- | --- | --- | --- |
| FWD_B, FWD_D, FWD_I | mb | batch | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | ic | input channel | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | ih | input height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | iw | input width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | oc | output channel | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | kh | kernel height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | kw | kernel width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | oh | output height | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | ow | output width | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | sh | height-wise stride | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | sw | width-wise stride | >=1 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | dh | height-wise dilation | >=0 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | dw | width-wise dilation | >=0 | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
| FWD_B, FWD_D, FWD_I | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | `oh=(ih-1)*sh+DKH-ph_l-ph_r; ow=(iw-1)*sw+DKW-pw_l-pw_r` |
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
| BWD_W, BWD_WB | mb | batch | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | ic | input channel | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | ih | input height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | iw | input width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | oc | output channel | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | kh | kernel height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | kw | kernel width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | oh | output height | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | ow | output width | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | sh | height-wise stride | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | sw | width-wise stride | >=1 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | dh | height-wise dilation | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | dw | width-wise dilation | >=0 | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | ph | height padding | 0<=ph<=(kh-1) x (dh+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | pw | width padding | 0<=pw<=(kw-1) x (dw+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | DKH | kernel height with dilation | DKH = 1 + (kh-1) x (dh+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |
| BWD_W, BWD_WB | DKW | kernel width with dilation | DKW = 1 + (kw-1) x (dw+1) | `DKH=1+(kh-1)*(dh+1); DKW=1+(kw-1)*(dw+1)` |

##### Example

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

When the convolution kernel or stride is greater than 1, the output size is determined by the preceding formula, and the contributions of overlapping positions are accumulated.

##### Backward Data and Weight Example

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

The 1×1 deconvolution in this example has no overlapping positions, and the gradients correspond to the scalar multiplication of the forward pass.

##### Overlap Accumulation Example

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

The middle position accumulates the contributions of two inputs, and the output width is `(2-1)*1+2=3`.

#### Concat

##### Function Description

**Function<a name="section137813644720"></a>**

Concatenates N tensors over the specified concat_dimension dimension (represented by C).

**Formula<a name="section986511368520"></a>**

$$
\mathrm{dst}(ou,c,in) = \operatorname{convert}\!\left(\mathrm{src}_i(ou,c^{\prime},in)\right).
$$

where:

$$
\mathrm{offset}_i = \sum_{j<i} C_j, \qquad c = \mathrm{offset}_i+c^{\prime}.
$$

The sizes of the non-concatenation axes of the input tensors must be the same. `convert` indicates converting input elements to the output type according to the supported data type combinations.

**Table 1** Formula parameters<a id="formula-parameter-description-6"></a>

<a name="table76401552018"></a>

| Parameter | Description |
| --- | --- |
| src | Input tensor |
| dst | Target tensor |
| ou | The outermost dimension |
| in | The innermost dimension |
| c | Dimensions to be concatenated |

The Concat does not distinguish between forward and backward propagation.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 2** Supported data type combinations<a id="supported-data-type-combinations"></a>

The supported data type combinations are as follows. Input elements can be converted to the output type according to the supported combinations.

<a name="table1614610477371"></a>

| src1 Data Type | src2 Data Type | ... | srcN Data Type | dst Data Type |
| --- | --- | --- | --- | --- |
| f32 | f32 | f32 | f32 | f32 |
| f16 | f16 | f16 | f16 | f16 |
| bf16 | bf16 | bf16 | bf16 | bf16 |
| s32 | s32 | s32 | s32 | s32 |
| s8 | s8 | s8 | s8 | s8 |
| u8 | u8 | u8 | u8 | u8 |

**Data Layout<a name="section93424011482"></a>**

Up to 5D tensors are supported. All input tensors must have the same number of dimensions and the same sizes on non-concatenation axes; the size of the concatenation axis can differ. The input and output data layouts must satisfy the supported combinations.

<a name="table632335215406"></a>

| Tensor Dimension | src1 / … / srcn / dst |
| --- | --- |
| 1D | a |
| 2D | ab, ba |
| 3D | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

**Parameter Constraints<a name="section48721810144817"></a>**

<a name="table155981927194219"></a>

| Field | Description | Value Range |
| --- | --- | --- |
| --sdt | src data type. | f32 f16 bf16 s32 s8 u8 |
| --ddt | dst data type. | f32 f16 bf16 s32 s8 u8 |
| --stag | src data layout. | a ab ba abc acb bac bca cab cba abcd abdc acbd acdb adbc adcb bacd bcda cdab cdba dcab abcde abced abdec acbde acdeb adecb bacde bcdea cdeab cdeba decab |
| --dtag | dst data layout. | a ab ba abc acb bac bca cab cba abcd abdc acbd acdb adbc adcb bacd bcda cdab cdba dcab abcde abced abdec acbde acdeb adecb bacde bcdea cdeab cdeba decab |
| --axis | Concatenation axis. | [0, dim_num - 1] |
| [problem dim] | Shape of src0 and src1. | N1xN11xN3xN4xN5: N1xN12xN3xN4xN5; sizes on non-concatenation axes must be the same. |

>![icon-note](public_sys-resources/icon-note.gif) **NOTE:**
> All input tensors must have the same data type. The input/output data type and data layout combinations are subject to `ValidateInput` and the reorder path, and sizes on non-concatenation axes must be the same.

##### Example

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

##### Function Description

**Function<a name="section137813644720"></a>**

Performs resampling operations on the input tensor. This operator uses two interpolation algorithms: Nearest Neighbor and Linear.

**Formula<a name="section785918461612"></a>**

The output coordinate y on each spatial axis maps to the input continuous coordinate:

$$
u(y) = \left(y+\frac{1}{2}\right)\frac{I_{\mathrm{in}}}{I_{\mathrm{out}}}-\frac{1}{2}.
$$

Nearest neighbor interpolation:

$$
i(y) = \operatorname{clip}\!\left(\operatorname{round}(u(y)),0,I_{\mathrm{in}}-1\right), \qquad Y_y = X_{i(y)}.
$$

Linear interpolation:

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

1D, 2D, and 3D spatial resampling are supported, corresponding to 3D, 4D, and 5D tensors, respectively. The interpolation weight is calculated separately for each spatial axis, and the weighted sum is then calculated using the product of the weights of all axes.

**Table 1** Formula parameters<a id="formula-parameter-description-7"></a>

<a name="table76401552018"></a>

| Parameter | Description |
| --- | --- |
| src | Input tensor |
| dst | Target tensor |
| n | Dimension 1 to be sampled |
| c | Dimension 2 to be sampled |
| ih | Input height |
| iw | Input width |
| oh | Output height |
| ow | Output width |

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

The data types supported by forward (FWD\_D) and backward (BWD\_D) are as follows; the data type combinations must pass `ValidateInput`. The examples use f32.

<a name="table1614610477371"></a>

| Propagation Direction | src Data Type | dst Data Type | diff_dst Data Type | diff_src Data Type |
| --- | --- | --- | --- | --- |
| FWD_D | f32, f16, bf16, s32, s8, u8 | f32, f16, bf16, s32, s8, u8 | - | - |
| BWD_D | - | - | f32, f16, bf16, s32, s8, u8 | f32, f16, bf16, s32, s8, u8 |

**Data Layout<a name="section93424011482"></a>**

3D to 5D tensors are supported. The data layouts are as follows. The data layout combinations must pass `ValidateInput`.

<a name="table632335215406"></a>

| Tensor Dimension | tag(src/dst/diff_dst/diff_src) |
| --- | --- |
| 3D | abc, acb |
| 4D | abcd, acdb |
| 5D | abcde, acdeb |

**Parameter Constraints<a name="section48721810144817"></a>**

<a name="table2056216016538"></a>

| Field | Value |
| --- | --- |
| --dir | FWD_D [default], BWD_D |
| --sdt | f32 [default], f16, bf16, s32, s8, u8 |
| --ddt | f32 [default], f16, bf16, s32, s8, u8 |
| --alg | nearest [default], linear |
| --tag | axb [default], abx |

The data layouts of the input and output must be the same, while the spatial dimension sizes can differ.

Examples of input and output shapes are as follows:

- 5D: mb4\_ic8\_id4od8\_ih4oh8\_iw4ow8; 4x8x4x4x4 input 4x8x8x8x8, output
- 4D: mb4\_ic8\_ih4oh8\_iw4ow8; 4x8x4x4 input 4x8x8x8, output
- 3D: mb4\_ic8\_iw4ow8; 4x8x4 input 4x8x8, output

When the spatial dimensions id, ih, iw, od, oh, and ow are too large, numerical precision errors may occur. It is recommended that each dimension size not exceed 20000.

##### Example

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

In this example, both spatial dimensions are enlarged by 2 times. Nearest neighbor interpolation copies each input element to the corresponding 2×2 area.

Nearest neighbor backward example (accumulating 4×4 output gradients into 2×2 input):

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

The backward constructor receives the TensorInfo of the output gradient `diff_dst` and the input gradient `diff_src` in order. `LINEAR` backward accumulates gradients to adjacent input positions according to the interpolation weights.

1D spatial example of linear interpolation:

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

The input coordinates corresponding to the four output positions are `[-0.25, 0.25, 0.75, 1.25]`, and positions outside the input range use the endpoint values.

#### Shuffle

##### Function Description

**Function<a name="section137813644720"></a>**

Shuffles tensor data along a Shuffle axis (dimension).

**Formula<a name="section1787522511317"></a>**

The formula is as follows:

$$
\mathrm{dst}(ou,c,in) = \mathrm{src}(ou,c^{\prime},in).
$$

where c' and c relate through the following equations:

$$
c = u + v\frac{C}{G}.
$$

$$
c^{\prime}=uG+v.
$$

where:

$$
0\le u<\frac{C}{G}, \qquad 0\le v<G.
$$

**Table 1** Formula parameters<a id="formula-parameter-description-8"></a>

<a name="table76401552018"></a>

| Parameter | Description |
| --- | --- |
| src | Input tensor |
| dst | Target tensor |
| c | Index on the Shuffle axis |
| `ou` | The outermost indexes |
| `in` | The innermost indexes |

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

Supported data types are as follows. The src and dst data types must be the same.

<a name="table1614610477371"></a>

| Propagation Direction | src Data Type | dst Data Type |
| --- | --- | --- |
| FWD_D | f32 | f32 |
| FWD_D | f16 | f16 |
| FWD_D | bf16 | bf16 |
| FWD_D | s32 | s32 |
| FWD_D | s8 | s8 |
| FWD_D | u8 | u8 |

**Data Layout<a name="section93424011482"></a>**

1D to 5D tensors are supported, and the input and output tensors must have the same shape and data layout. The supported data layouts are as follows.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 1D | a | a |
| 2D | ab, ba | ab, ba |
| 3D | abc, acb, bac, bca, cab, cba | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

**Parameter Constraints<a name="section48721810144817"></a>**

<a name="table117509316375"></a>

| Field | Description | Value Range |
| --- | --- | --- |
| --dir | Propagation direction. | Default: FWD_D |
| --dt | src and dst data type. | Default: f32 f16 bf16 s32 s8 u8 |
| --tag | src and dst data memory layout. | a ab ba abc acb bac bca cab cba abcd abdc acbd acdb adbc adcb bacd bcda cdab cdba dcab abcde abced abdec acbde acdeb adecb bacde bcdea cdeab cdeba decab |
| --axis | Dimension where the axis lies. | [0, Tensor dimension-1] |
| --group | Group size. | Integer greater than or equal to 1 that divides the length of the shuffle axis. |
| [shuffle_desc] | src or dst scale | N1xN2xN3…xN5 |

##### Example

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

In this example, a Shuffle axis of length 4 is divided into 2 groups. The number of groups must divide the length of the Shuffle axis. `ShuffleLayer` provides only the forward `Run` interface.

#### Reorder

##### Function Description

**Function<a name="section137813644720"></a>**

Reorders tensors into arbitrary memory layout formats and data types, and scales the data.

**Formula<a name="section94655517136"></a>**

The formula is as follows:

$$
\mathrm{dst}_{\pi(i)} = \operatorname{convert}_{\mathrm{dst}}\!\left(\alpha\,\mathrm{src}_i\right).
$$

where `pi` is the index mapping determined by the source and destination data layouts and strides. The `Run` scaling parameter `alpha` defaults to 1. The general scaling path with `alpha!=1` uses F32 temporary values; when `alpha==1`, elements can be converted or copied directly.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 1** Supported parameter data types<a id="supported-parameter-data-types"></a>

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s32 | s32 |
| s8 | s8 |
| u8 | u8 |

The following table lists common combinations of the same data type. Data type conversion must use combinations supported by `ReorderLayer`.

**Data Layout<a name="section93424011482"></a>**

1D to 5D tensors are supported. The following data layout formats are supported.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 1D | a | a |
| 2D | ab, ba | ab, ba |
| 3D | abc, acb, bac, bca, cab, cba | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

##### Example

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

The destination `TensorInfo` specifies the output data layout and data type, and `alpha` specifies the scaling coefficient.

Data layout and type conversion do not change the logical shape; the physical storage order is determined by the destination data layout:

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

This example converts F32 to S32 and changes the physical layout from `ab` to `ba`. The logical matrix remains `[[1,2,3],[4,5,6]]`.

#### Pool

##### Function Description

**Function<a name="section137813644720"></a>**

Implements pooling operations (maximum and average) to reduce tensor dimensions while preserving key features.

**Formula<a name="section_pool_formula"></a>**

The window start index is:

$$
i = os-p_l+k(d+1).
$$

The output size is:

$$
O = \left\lfloor\frac{I+p_l+p_r-\bigl((K-1)(d+1)+1\bigr)}{s}\right\rfloor+1.
$$

Let V be the set of valid window elements. The pooling result is:

$$
Y_o = \begin{cases}
\displaystyle\max_{i\in V}X_i, & \mathrm{MAX}, \\[4pt]
\displaystyle\frac{\sum_{i\in V}X_i}{\prod_a K_a}, & \mathrm{AVG\_INCLUDE\_PADDING}, \\[8pt]
\displaystyle\frac{\sum_{i\in V}X_i}{\lvert V\rvert}, & \mathrm{AVG\_EXCLUDE\_PADDING}.
\end{cases}
$$

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

<a name="table57399501403"></a>

| Propagation Direction | src Data Type | dst Data Type | alg Type |
| --- | --- | --- | --- |
| forward/backward | f32 | f32 | MAX, AVG_INCLUDE_PADDING, AVG_EXCLUDE_PADDING |
| forward/backward | f16 | f16 | MAX, AVG_INCLUDE_PADDING, AVG_EXCLUDE_PADDING |
| forward/backward | bf16 | bf16 | MAX, AVG_INCLUDE_PADDING, AVG_EXCLUDE_PADDING |
| forward | s8 | s8 | MAX, AVG_INCLUDE_PADDING, AVG_EXCLUDE_PADDING |
| forward | u8 | u8 | MAX, AVG_INCLUDE_PADDING, AVG_EXCLUDE_PADDING |
| forward | s32 | s32 | MAX, AVG_INCLUDE_PADDING, AVG_EXCLUDE_PADDING |

**Data Layout<a name="section93424011482"></a>**

1D, 2D, and 3D spatial pooling are supported, corresponding to `[N,C,W]`, `[N,C,H,W]`, and `[N,C,D,H,W]`, that is, 3D to 5D tensors. The input and output data layouts must be the same and must be standard ABX or AXB layouts. The lengths of stride, kernel, dilation, and left/right padding all equal the number of spatial dimensions.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 3D | abc, acb | Same as src |
| 4D | abcd, acdb | Same as src |
| 5D | abcde, acdeb | Same as src |

##### Example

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

##### Training Workspace and Backward Example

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
    std::uint8_t workspace[1]{};  // Use U8 for indexes of the 2x2 window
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

The MAX training forward pass saves maximum indexes in the workspace. The backward pass uses this workspace to write output gradients to the positions of the maximum values within each window. Average pooling backward can receive a null pointer.

Padding examples for the two average pooling modes:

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

The window contains 1 input element and 2 padding elements. The denominator of `AVG_INCLUDE_PADDING` is 3, and the denominator of `AVG_EXCLUDE_PADDING` is 1.

#### Batch Normalization (bnormal)

##### Function Description

**Function<a name="section137813644720"></a>**

Performs batch normalization on tensors.

**Formula<a name="section1926583913127"></a>**

The formula is as follows:

$$
\begin{aligned}
\mu_c&=\frac{1}{M}\sum_{n,s}x_{n,c,s},\\
\sigma^2_c&=\frac{1}{M}\sum_{n,s}\left(x_{n,c,s}-\mu_c\right)^2,\\
y_{n,c,s}&=\gamma_c\frac{x_{n,c,s}-\mu_c}{\sqrt{\sigma^2_c+\varepsilon}}+\beta_c.
\end{aligned}
$$

where `M` is the number of elements in channel `c` participating in statistics, and `s` traverses spatial or sequence positions other than the channel dimension. When `USE_GLOBAL_STATS` is not set, the mean and variance of the current input are calculated; when it is set, the statistics passed by the caller are used. The interface does not maintain moving averages across batches.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

<a name="table5676154241615"></a>

| Propagation Direction | src / dst Data Type |
| --- | --- |
| `FORWARD_INFERENCE` / `FORWARD_TRAINING` | f32, bf16, f16, s8; the input and output have the same TensorInfo. |
| `BACKWARD_DATA` | f32, bf16, f16; src, diff_dst, and diff_src have the same TensorInfo, and scale/shift gradients use F32. |

`BatchNormalizationLayerBWD` uses `Propagation::BACKWARD_DATA` and does not support `Propagation::BACKWARD`. When calculating scale/shift gradients, the corresponding output buffers must be provided.

**Data Layout<a name="section93424011482"></a>**

2D to 5D tensors are supported. The input contains two logical dimensions, batch and channel, and the input and output have the same data layout. Both statistics and scale/shift contain C F32 elements.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 2D | ab, ba | ab, ba |
| 3D | abc, acb, bac, bca, cab, cba | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

##### Example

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

This example normalizes the two channels separately with `epsilon=1e-5`. The forward input also supports S8, and the TensorInfo of statistics and scale/shift uses F32.

Training backward example:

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

When `USE_GLOBAL_STATS` is not set, backward propagation calculates scale/shift gradients using the statistics of the current batch. When it is set, only the passed statistics are used to calculate `diffSrc`.

Training forward and fused ReLU example:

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
    std::uint8_t reluWorkspace[4]{};  // One byte per output element
    trainBn.Run(src, trainDst, scale, shift, trainMean, trainVariance, true, 1.0e-5f,
        reluWorkspace);

    Print("trainMean", trainMean);
    Print("trainVariance", trainVariance);
    Print("trainDst", trainDst);
    return 0;
}
```

Training forward with fused ReLU requires a workspace. Backward propagation must use the same flags and receive the workspace saved by the forward pass.

#### Local Response Normalization (lrn)

##### Function Description

**Function<a name="section137813644720"></a>**

Performs local response normalization. `LRNormAlgorithmKind` supports two algorithms: `WITHIN` and `ACROSS`. `localSize` must be greater than 0, and the input and output tensors must have the same shape, data layout, and data type.

**Formula<a name="section551296171214"></a>**

The mathematical expression of `ACROSS` (cross-channel window) is:

$$
\mathrm{dst}_i=\mathrm{src}_i\left(k+\frac{\alpha}{\mathrm{size}}\sum_{j\in W_i}\mathrm{src}_j^2\right)^{-\beta},
\qquad \mathrm{size}=\mathrm{localSize}
$$

The mathematical expression of `WITHIN` (spatial window) is:

$$
\mathrm{dst}_i=\mathrm{src}_i\left(k+\frac{\alpha}{\mathrm{size}}\sum_{j\in W_i}\mathrm{src}_j^2\right)^{-\beta},
\qquad \mathrm{size}=\mathrm{localSize}^{\mathrm{numDims}-2}
$$

In `ACROSS`, `W_i` indicates the channel window centered on the current channel; in `WITHIN`, `W_i` indicates the local window on each spatial axis.

The radius on each side of the window is `floor((localSize-1)/2)`. Positions outside the tensor boundary do not participate in the summation, and the normalization denominator still uses `size`. Using a positive odd value for `localSize` is recommended so that the full window width equals `localSize`.

Let $\omega_i=k+\frac{\alpha}{\mathrm{size}}\sum_{j\in W_i}\mathrm{src}_j^2$; the backward formula is:

$$
\mathrm{diff\_src}_j
=\mathrm{diff\_dst}_j\,\omega_j^{-\beta}
-\frac{2\alpha\beta}{\mathrm{size}}\,\mathrm{src}_j
\sum_{i:\,j\in W_i}\mathrm{diff\_dst}_i\,\mathrm{src}_i\,\omega_i^{-\beta-1}
$$

**Table 1** Formula parameters<a id="formula-parameter-description-9"></a>

<a name="table153896413116"></a>

| Parameter | Description |
| --- | --- |
| dst | Target tensor |
| src | Input tensor |
| k | Local constant |
| alpha | Response scaling coefficient |
| beta | Power exponent; the result uses the negative of this exponent. |

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 2** Supported parameter data types<a id="supported-parameter-data-types-1"></a>

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**Data Layout<a name="section93424011482"></a>**

3D to 5D tensors are supported. The following data layout formats are supported.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 3D | abc, acb, bac, bca, cab, cba | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

##### Example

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

In this example, the `WITHIN` window contains only the current element. With `alpha=1`, `beta=0.5`, `k=1`, and `localSize=1`, the calculation formula is `x / sqrt(1+x*x)`.

LRN backward example:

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

In this example, the derivative is `(1+x*x)^(-3/2)`.

Cross-channel example:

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

The sum of squares of the window elements of both channels is `1²+2²`. At the boundary, there are only two valid channels, and the denominator is calculated as `sqrt(1+5/3)` with `size=3`.

#### Reduction

##### Function Description

**Function<a name="section137813644720"></a>**

Performs the specified reduction operation on one or more dimensions of a tensor, supporting MAX, MIN, SUM, MUL, MEAN, and four `NORM_LP_*` norm operations.

**Formula<a name="section357614211117"></a>**

The formula is as follows:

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

MAX, MIN, SUM, MUL, and MEAN perform the corresponding operations on the reduction set R(f), respectively.

**Table 1** reduce\_op algorithm operations<a id="reduce-op-algorithms"></a>

<a name="table1429931423412"></a>

| reduce_op | Function |
| --- | --- |
| MAX | $\max_{r\in R(f)}\mathrm{src}_r$: Obtains the maximum value of the tensor along the reduction dimension. |
| MIN | $\min_{r\in R(f)}\mathrm{src}_r$: Obtains the minimum value of the tensor along the reduction dimension. |
| SUM | $\sum_{r\in R(f)}\mathrm{src}_r$: Obtains the sum of the elements of the tensor along the reduction dimension. |
| MUL | $\prod_{r\in R(f)}\mathrm{src}_r$: Obtains the product of the elements of the tensor along the reduction dimension. |
| MEAN | $\frac{1}{\lvert R(f)\rvert}\sum_{r\in R(f)}\mathrm{src}_r$: Obtains the mean of the elements of the tensor along the reduction dimension. |
| NORM_LP_MAX | $\max\left(S_f,\varepsilon\right)^{1/p}$ |
| NORM_LP_SUM | $\left(S_f+\varepsilon\right)^{1/p}$ |
| NORM_LP_POWER_P_MAX | $\max\left(S_f,\varepsilon\right)$ |
| NORM_LP_POWER_P_SUM | $S_f+\varepsilon$ |

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 2** Supported parameter data types<a id="supported-parameter-data-types-2"></a>

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |

**Data Layout<a name="section93424011482"></a>**

1D to 5D tensors are supported. The following data layout formats are supported.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 1D | a | a |
| 2D | ab | ab |
| 3D | abc | abc |
| 4D | abcd | abcd |
| 5D | abcde | abcde |

**Parameter Constraints<a name="section48721810144817"></a>**

The length of the dst tensor along the reduction dimension must be 1. For example:

- For a 5D src tensor 5x6x7x8x9 and a 5D dst tensor 1x1x1x1x1, the reduction dimensions are the entire tensor (dimensions 1 to 5).
- For a 5D src tensor 5x6x7x8x9 and a 5D dst tensor 5x6x7x8x1, the reduction dimension is the innermost dimension (dimension 5).

##### Example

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

`p` and `eps` are used only for the four `NORM_LP_*` norm operations.

The following example runs all reduction algorithms using the same input. `p=2` and `eps=1` affect only the `NORM_LP_*` norm operations.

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

This example uses `p=2`, so `S_f=1²+2²+3²+4²=30`. The interface does not validate `p` and `eps`; the caller must ensure that the parameters meet the norm calculation requirements, for example, `p>0` and `eps>=0`.

#### PReLU

##### Function Description

**Function<a name="section137813644720"></a>**

Parametric Rectified Linear Unit; uses trainable slope parameters to handle negative inputs.

**Formula<a name="section2679111817111"></a>**

The forward formula is as follows:

$$
y_i = \begin{cases}
x_i, & x_i\ge 0, \\
w_{\operatorname{map}(i)}x_i, & x_i<0.
\end{cases}
$$

The backward formula is as follows:

$$
\begin{aligned}
\mathrm{d}x_i &= \begin{cases}
\mathrm{d}y_i, & x_i>0, \\
w_{\operatorname{map}(i)}\mathrm{d}y_i, & x_i\le 0,
\end{cases} \\[6pt]
\mathrm{d}w_j &= \sum_{i:\,\operatorname{map}(i)=j}\min(x_i,0)\,\mathrm{d}y_i.
\end{aligned}
$$

The forward pass returns the input value when x=0; the backward pass uses the weight branch when x<=0.

The weight and the input tensor must have the same number of dimensions; each dimension length must match that of the input or be 1. A length of 1 is used according to broadcasting rules.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 1** Supported parameter data types<a id="supported-parameter-data-types-3"></a>

The following table lists common data type combinations. Other combinations depend on the type conversion path and the target platform.

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s32 | s32 |
| s8 | s8 |
| u8 | u8 |

**Data Layout<a name="section93424011482"></a>**

1D to 5D tensors are supported. The following data layout formats are supported.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 1D | a | a |
| 2D | ab, ba | ab, ba |
| 3D | abc, acb, bac, bca, cab, cba | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

##### Example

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

A single slope with shape `{1,1}` can be broadcast to the entire tensor.

PReLU backward example:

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

The input gradient corresponding to a negative input is `wei*diffDst`; its sign is determined by the slope and the output gradient.

#### Binary

##### Function Description

**Function<a name="section137813644720"></a>**

Performs a binary operation element-wise on two input tensors, with support for data type conversion and data reordering.

**Formula<a name="section47591642191011"></a>**

The formula is as follows:

$$
\mathrm{dst}_i = \operatorname{convert}_{\mathrm{dst}}\!\left(
\operatorname{op}\!\left(
\mathrm{scale}_0\,\mathrm{src}_{0,\pi_0(i)},\,
\mathrm{scale}_1\,\mathrm{src}_{1,\pi_1(i)}
\right)\right).
$$

When the input axis length is 1, `pi_0` or `pi_1` maps elements according to broadcasting rules. `scale_0` and `scale_1` are input scaling coefficients of `Run`, both defaulting to 1. Type conversion or scaling calculations use F32 temporary buffers; when both operands are F16 with no scaling, F16 calculation can be used, and when both operands are S64 with no scaling, an integer calculation path is used.

**Table 1** Operator operations<a id="op-operations"></a>

The operations supported by `BinaryFunction` are listed in the following table. The input tensors must have the same number of dimensions, and a dimension of length 1 can be broadcast to the output.

<a name="table1429931423412"></a>

| binary_op | Function |
| --- | --- |
| ADD | Addition |
| DIV | Division |
| MAX | Element-wise maximum |
| MIN | Element-wise minimum |
| MUL | Multiplication |
| SUB | Subtraction |
| GE | Greater than or equal to |
| GT | Greater than |
| LE | Less than or equal to |
| LT | Less than |
| EQ | Equal to |
| NE | Not equal to |
| FLOORMOD | Floor modulo |

The binary operator does not distinguish between forward and backward propagation.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 2** Supported parameter data types<a id="supported-parameter-data-types-4"></a>

Inputs and outputs support different element types and data layouts; conversion combinations are subject to the calculation path and target platform. The following table lists common combinations.

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s32 | s32 |
| s8 | s8 |
| u8 | u8 |

**Data Layout<a name="section93424011482"></a>**

1D to 5D tensors are supported. Common data layouts are listed in the following table. Inputs and outputs can use different supported layouts.

<a name="table632335215406"></a>

| Tensor Dimension | src0/src1 Data Layout | dst Data Layout |
| --- | --- | --- |
| 1D | a | a |
| 2D | ab, ba | ab, ba |
| 3D | abc, acb, bac, bca, cab, cba | abc, acb, bac, bca, cab, cba |
| 4D | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab | abcd, abdc, acbd, acdb, adbc, adcb, bacd, bcda, cdab, cdba, dcab |
| 5D | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab | abcde, abced, abdec, acbde, acdeb, adecb, bacde, bcdea, cdeab, cdeba, decab |

##### Example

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

The following example runs all `BinaryFunction` operations and demonstrates broadcasting and comparison results. In comparison results, 1 indicates true and 0 indicates false.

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

`FLOORMOD` is defined by floor rounding, and its mathematical expression is `a-floor(a/b)*b`.

Input scaling is performed before the binary operation. Calling `add.Run(a, b, out, 2.0f, 0.5f)` for the first example produces `[7, 9]`.

#### RNN

##### Function Description

**Function<a name="section137813644720"></a>**

Recurrent neural network operator; processes sequence data by time step and updates hidden states.

**Formula<a name="section11677175919911"></a>**

Gated calculations are specified by `RnnAlgorithm`. The core formulas of each algorithm are as follows, where the subscript `t` indicates the time step, $\odot$ indicates element-wise multiplication, and the juxtaposition of a matrix and a vector indicates matrix multiplication.

Normal RNN:

$$
\begin{aligned}
a_t &= W_x x_t + W_h h_{t-1} + b, \\
h_t &= \phi(a_t).
\end{aligned}
$$

LSTM:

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

GRU:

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

AUGRU uses the attention score `a_t` to adjust the update gate:

$$
\begin{aligned}
u'_t &= (1-a_t)u_t, \\
h_t &= u'_t \odot h_{t-1} + (1-u'_t) \odot n_t.
\end{aligned}
$$

LBR_GRU/LBR_AUGRU first computes the recurrent term of the candidate state $q_t=U_b h_{t-1}+b_b$, and then uses $r_t\odot q_t$. LBR_AUGRU replaces $u_t$ with $u'_t$. The gate order and data layout of the tensors are specified by `RnnCfg`.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 1** Supported parameter data types<a id="supported-parameter-data-types-5"></a>

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| bf16 | bf16 |

**Data Layout<a name="section93424011482"></a>**

The data layout is fixed.

<a name="table632335215406"></a>

| Input Data | Dimension | Layout |
| --- | --- | --- |
| src_layer | 3 | {time_step, batch, slc} |
| src_iter | 4 | {layer_num, dir, batch, sic} |
| weight_layer | 5 | {layer_num, dir, slc, gates, dhc} |
| weight_iter | 5 | {layer_num, dir, sic, gates, dhc} |
| dst_layer | 3 | {time_step, batch, dst_channels}; the sum of unidirectional/bidirectional outputs is dic, and the concatenation of bidirectional outputs is 2*dic. |
| dst_iter | 4 | {layer_num, dir, batch, dic} |

`execDir` supports `L2R`, `R2L`, `BI_CONCAT`, and `BI_SUM`. For unidirectional mode, `nDir=1`; for bidirectional mode, `nDir=2`. `RnnCfg::dlc` indicates the output width of each direction and takes the value `dic`; for bidirectional concatenation, `dstLayerLd` and the last dimension of the output tensor must hold `2*dic` elements.

For LSTM, the shapes of `src_iter_c` and `dst_iter_c` are `{layer_num, dir, batch, dhc}`; the peephole weight shape is `{layer_num, dir, 3, dhc}`, and the projection weight shape is `{layer_num, dir, dhc, dic}`. The bias shape is `{layer_num, dir, nBias, dhc}`; for normal RNN, LSTM, GRU, and AUGRU, `nBias=nGates`, and for LBR_GRU and LBR_AUGRU, `nBias=4`. The attention shape is `{time_step, batch}`.

`RnnAlgorithm` supports `RNN`, `LSTM`, `GRU`, `LBR_GRU`, `AUGRU`, and `LBR_AUGRU`, and the activation functions support `RELU`, `TANH`, and `LOGISTIC`. The parameter constraints are as follows:

- `nGates`: 1 for normal RNN, 4 for LSTM, and 3 for GRU, AUGRU, and their LBR variants.
- Normal RNN and GRU series require `dhc==dic`.
- GRU and its variants require `sic==dic`; all algorithms require `sic==dic` when `nIter!=1`.
- When `nLayer!=1`, `slc==dic` is required.

Gate storage order: LSTM is `[i, f, g, o]`; GRU, AUGRU, and their LBR variants are `[u, r, n]`. The fourth item of the LBR bias is the recurrent bias of the candidate state. `ActivateFunctionRNN` is used only for normal RNN; the LSTM and GRU series use their respective sigmoid and tanh gate functions.

The forward pass supports F32 and BF16, and bias can use the same type; the BF16 path also supports F32 bias. For backward propagation, diffSrc, diffWeight, diffDst, and diffBias support only F32. AUGRU and LBR_AUGRU must provide attention. LSTM must provide input and output cell states; peephole and projection weights are optional. When projection is not used, `dhc==dic` is required, and BF16 does not support projection.

##### Example

The following example runs a single-layer, single-step, single-batch normal RNN. `src[0]` and `src[1]` are the layer and iter inputs, respectively; `weight[0]` and `weight[1]` are the corresponding weights. The src and dst pointer arrays each reserve 3 slots, and the weight pointer array reserves 4 slots; unused weights are filled with `nullptr`. The example allocates placeholder buffers for unused cell states.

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
    cfg.nBias = cfg.nGates; cfg.alpha = 0.0f;  // Negative slope for RELU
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

The forward calculation in this example is `relu(0.5 * 2 + 0.0 * 0 + 1)`. LSTM must also provide cell states through `src[2]` and `dst[2]`; `weight[2]` and `weight[3]` are used for the optional peephole and projection weights, respectively. AUGRU and LBR_AUGRU must provide attention.

##### Training Forward and Backward Example

The following example uses single-layer, single-step, single-batch, single-channel F32 data. The training forward pass saves the workspace, and the backward input is `diff_dst_layer=1` and `diff_dst_iter=0`. The workspace size applies only to this example; for other configurations, recalculate it based on the tensor dimensions.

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
    cfg.nBias = cfg.nGates; cfg.alpha = 0.0f;  // Negative slope for RELU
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
    trainCfg.wsBiasOffset = trainCfg.wsGridCompOffset;  // Normal RNN has no grid buffer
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

The backward pass must use the workspace saved by the forward pass. The data layout and leading dimension of backward weights usually differ from those of the forward pass. This example is a scalar configuration, so the forward and backward passes use the same settings. For other configurations, refer to `SetRnnBwd` in `rnn_fuzz.cpp`.

##### Forward Examples of Six RNN Algorithms

The following examples run the six algorithms separately. Weights and biases are all 0, the initial hidden state is 2, the initial LSTM cell state is 0, and AUGRU attention is 0.5. Each algorithm sets the number of gates, additional LBR biases, and LSTM cell states separately.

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
    cfg.nBias = cfg.nGates; cfg.alpha = 0.0f;  // Negative slope for RELU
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

In each example, `h1` is the same as `y`, and the LSTM `c1=0`.

The examples cover the basic forward pass of the six algorithms and the backward pass of normal RNN. Multi-step, multi-layer, bidirectional, and LSTM peephole/projection combinations require separate tensor and workspace configuration.

#### Group Normalization

##### Function Description

**Function<a name="section18490758167"></a>**

Performs group normalization by channel.

**Formula<a name="section410618106713"></a>**

The formula is as follows:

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

The shape of the input `src` is $N,C,S_1,\ldots,S_r$, supporting 2D to 5D ($r$ can be 0 to 3). The number of groups is $G$, and $C$ must be divisible by $G$. $s$ traverses spatial or sequence positions, and $\mathcal{G}_{n,g}$ represents all elements of group $g$ in batch $n$, with $g(c)=\lfloor c/C_G\rfloor$. When $r=0$, the empty product $\prod_{a=1}^{0}S_a=1$.

- $C_G=\frac{C}{G}$
- $c_g\in[0,C_G)$
- $\gamma,\beta$: scale and shift coefficients
- $\mu,\sigma^2$: mean and variance

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 1** Supported parameter data types<a id="supported-parameter-data-types-6"></a>

The following table lists common src and dst data type combinations. Other combinations depend on the internal reorder path and the target platform; when scale and shift are enabled, the corresponding tensors use F32.

<a name="table1614610477371"></a>

| src Data Type | dst Data Type |
| --- | --- |
| f32 | f32 |
| f16 | f16 |
| bf16 | bf16 |
| s8 | s8 |
| u8 | u8 |

The data types of mean, variance, scale, and shift are all f32, regardless of the data types of src and dst.

**Data Layout<a name="section93424011482"></a>**

2D to 5D tensors are supported, and the input and output have the same data layout, as shown in the following table.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 2D | ab | ab |
| 3D | abc, acb | abc, acb |
| 4D | abcd, acdb | abcd, acdb |
| 5D | abcde, acdeb | abcde, acdeb |

##### Example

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

In this example, the number of groups is 1, and the statistics cover the four elements of two channels.

##### Backward Example with Fixed and Dynamic Statistics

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

In fixed statistics mode, the forward statistics are treated as constants, and `diffSrc=diffDst*scale/sqrt(variance+epsilon)`. The shape of the backward `statInfo` is `[batch, group]`, which is `[1,1]` in this example, corresponding to the mean and variance saved by the forward pass.

In dynamic statistics mode, `USE_GLOBAL_STATS` is not set, and the gradients of the mean and variance with respect to the input must be calculated.

#### SparseGemm

##### Function Description

**Function<a name="section37397211989"></a>**

Computes the product of a sparse matrix in CSR (Compressed Sparse Row) format and a dense matrix.

**Formula<a name="section16446331789"></a>**

The SparseGemm operator computes the following matrix multiplication:

$$
C=\alpha A B+\beta C
$$

where:

- A: sparse matrix
- B: dense matrix
- C: output matrix
- α, β: and optional scaling coefficients

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

**Table 1** Supported parameter data types<a id="supported-parameter-data-types-7"></a>

<a name="table1614610477371"></a>

| A Data Type | B Data Type | C Data Type |
| --- | --- | --- |
| f32 | f32 | f32 |

**Data Layout<a name="section43231317346"></a>**

<a name="table14738119132511"></a>

| Tensor Dimension | A Data Layout | B Data Layout | C Data Layout |
| --- | --- | --- | --- |
| 2D | Layout::AB | Layout::AB | Layout::AB |

##### Example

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
    // A = [[1, 0, 2], [0, 3, 0]], CSR row start/end pointers and column indexes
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
    // When beta=1, accumulate C from before the call into the matrix multiplication result.
    std::fill(c, c + 4, 1.0f);
    spmm.Run(aValues, b, c, 1.0f, 1.0f);
    Print("cAccumulated", c);
    return 0;
}
```

The CSR `pntrb`, `pntre`, and `idx` must be consistent with the storage order of `nnz` and values. Only 2D, F32, and `Layout::AB` are supported.

The matrix shapes must satisfy `A=[M,K]`, `B=[K,N]`, and `C=[M,N]`, and `nnz>0`. `pntrb` and `pntre` each contain M elements, representing the half-open intervals of each row's non-zero elements in values and idx; idx and values each contain nnz elements, with column indexes in the range `[0,K)`. The caller must ensure that the CSR data and matrix dimensions are valid; the interface does not fully validate these conditions.

When `beta` is non-zero, `Run` accumulates into the C buffer from before the call. This example initializes `c` to an all-ones matrix, then executes accumulation with `beta=1` and prints `cAccumulated`.

#### MultiHead Attention (MHA)

##### Function Description

**Function<a name="section137813644720"></a>**

MultiHead Attention (MHA) operator; computes the scaled dot product of Query and Key for each head, adds an optional mask, performs Softmax, multiplies by Value, and concatenates the results of all heads along the last dimension. It supports self-attention and cross-attention, and the Query and Key sequence lengths can differ.

By default, the calculation path is selected based on the Query sequence length: when the length is 1, no-pack GEMV is used, reading K and V in their native layout directly; when the length is greater than 1, packed batch GEMM is used. `MultiHeadAttentionOptions` can specify the algorithm, number of threads, and GEMV mode.

**Formula<a name="section1926583913127"></a>**

The formula is as follows:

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

The outputs of all heads are concatenated along the last dimension: $O_{\mathrm{flat}}[b,q,hD+d]=O_{b,q,h,d}$. $M$ is an optional additive mask that supports batch broadcasting; $\mathrm{scale}$ usually takes $1/\sqrt{D}$.

where:

- B: batch size.
- H: number of attention heads.
- Sq: Query sequence length.
- Sk: Key and Value sequence length.
- d: number of features per head, corresponding to the constructor parameter `headDim`, denoted as D in the formula.
- hidden: number of hidden features, `hidden = H * d`.
- scale: attention scaling coefficient, usually `1/sqrt(d)`.
- mask: optional additive mask, added to the attention scores before Softmax.
- Q, K, V, O: input and output matrices, all stored in row-major order.

##### Feature Scope

**Data Types<a name="section3831134894711"></a>**

<a name="table5676154241615"></a>

| Propagation Direction | src / dst Data Type |
| --- | --- |
| forward | f32 |

> ![icon note](public_sys-resources/icon-note.gif) **NOTE:**
> Only forward calculation is supported. Query, Key, Value, mask, and output are all of data type f32.

**Data Layout<a name="section93424011482"></a>**

Only 3D tensors and the abc layout are supported. Inputs and outputs are stored contiguously in row-major order, and dimension reordering is not supported.

<a name="table632335215406"></a>

| Tensor Dimension | src Data Layout | dst Data Layout |
| --- | --- | --- |
| 3D | abc | abc |

The shapes and layouts of the input and output tensors are as follows.

<a name="table1632314522812"></a>

| Parameter | Shape | Description |
| --- | --- | --- |
| Q | [B, Sq, H*d] | Query; multiple heads are interleaved along the last dimension |
| K | [B, Sk, H*d] | Key; multiple heads are interleaved along the last dimension |
| V | [B, Sk, H*d] | Value; multiple heads are interleaved along the last dimension |
| mask | [B, 1, 1, Sk] or [1, 1, 1, Sk] | Optional additive mask; no masking is performed when empty |
| out | [B, Sq, H*d] | Output; results of all heads are concatenated along the last dimension |

**Parameter Constraints<a name="section48721810144817"></a>**

- batch, Sq, Sk, H, and d must all be greater than 0, and the product of dimensions must not overflow.
- Q, K, V, mask, and output support only f32 and are all stored contiguously in row-major order.
- mask is broadcast along the head dimension and Query sequence dimension. `maskBatchBroadcast` specifies the mask form along the batch dimension: `[B, 1, 1, Sk]` for per-batch masks, and `[1, 1, 1, Sk]` for a mask shared by all batches.
- When K and V use the same interleaved buffer `[B, Sk, 2*H*d]`, set `MultiHeadAttentionOptions::kvMerged`. For each row, the first `H*d` columns store Key and the latter `H*d` columns store Value, with a row stride of `2*H*d`.
- An explicit workspace must contain at least `GetWorkspaceSize()` bytes; if no workspace is passed, the operator allocates and releases it internally.
- The SVE vector lengths of the thread that constructs the operator and the thread that calls `Run` must be the same; otherwise, the interface returns an error.
- If a row of attention scores contains NaN, the Softmax results of that row are all NaN; if all values are negative infinity, the results are all 0; if the row contains positive infinity, the positions corresponding to positive infinity share the probability equally.

##### Example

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

In this example, the attention scores are `[1, 0]`, and the Softmax probabilities are approximately `[0.7310586, 0.2689414]`. Q, K, V, and out must be F32 row-major contiguous buffers of shape `[B, S, H*d]`.

##### Mask, Explicit Workspace, and No-Pack Path Example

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
    float mask[] = {0.0f, -1.0e30f};  // [1, 1, 1, Sk], mask the second key
    std::vector<float> workspace(
        (maskedMha.GetWorkspaceSize() + sizeof(float) - 1) / sizeof(float));
    float maskedOut[2]{};
    maskedMha.Run(q, k, v, mask, maskedOut, workspace.data());

    Print("maskedOut", maskedOut);
    return 0;
}
```

`maskBatchBroadcast=true` uses the shared mask `[1,1,1,Sk]`. `CLASSIC_NO_PACK` reads K and V directly in the `[B,S,H*d]` layout. The workspace must contain at least `GetWorkspaceSize()` bytes; when allocating a float array, round up the size.

##### Multi-Head, Pack Path, and Merged K/V Example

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
    // Each row stores the two heads of K first, then the two heads of V.
    float mergedKv[] = {0, 0, 1, 10, 0, 0, 3, 30};  // [1, 2, 4]
    float packedOut[4]{};
    packedMha.Run(packedQ, mergedKv, mergedKv + 2, nullptr, packedOut);

    Print("packedOut", packedOut);
    return 0;
}
```

In this example, both attention scores of each head are 0, and both probabilities are 0.5; each Query obtains the average of the Values. When K and V are merged, two pointers are still required; the Value pointer is the buffer start address plus `H*d`.

`AttentionAlgorithm` supports `AUTO`, `CLASSIC`, and `CLASSIC_NO_PACK`. `AttentionGemvMode` supports `OFF`, `QK`, `PV`, and `ALL`, and controls only the no-pack path. `numThreads` specifies the number of outer worker threads for the no-pack path; 0 indicates one thread.

## Change History

| Version | Date | Description |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | This is the first official release. |
