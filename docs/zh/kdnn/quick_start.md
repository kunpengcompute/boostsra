# 快速入门

本章节提供KDNN的快速入门示例。需遵循[《安装指南》](./installation_guide.md)的步骤完成KDNN的安装。

## 矩阵乘算子调用示例

### 示例代码

创建`matmul_example.cpp`：

```cpp
#include "kdnn.hpp"

#include <cstddef>
#include <iomanip>
#include <iostream>

using namespace KDNN;

int main()
{
    std::cout << std::fixed << std::setprecision(6);

    TensorInfo aInfo{Shape{2, 2}, Element::TypeT::F32, Layout::AB};
    TensorInfo bInfo{Shape{2, 2}, Element::TypeT::F32, Layout::AB};
    TensorInfo cInfo{Shape{2, 2}, Element::TypeT::F32, Layout::AB};

    Gemm matmul(aInfo, bInfo, cInfo);

    float a[] = {1, 2, 3, 4};
    float b[] = {5, 6, 7, 8};
    float c[4]{};

    matmul.Run(a, b, c);

    std::cout << "c=[";
    for (std::size_t i = 0; i < 4; ++i) {
        if (i != 0) {
            std::cout << ", ";
        }
        std::cout << c[i];
    }
    std::cout << "]\n";
    return 0;
}
```

### 编译命令

```bash
g++ -O2 -std=c++17 matmul_example.cpp \
    -I/usr/local/kdnn/include \
    -L/usr/local/kdnn/lib/omp \
    -lkdnn -fopenmp \
    -Wl,-rpath,/usr/local/kdnn/lib/omp \
    -o matmul_example
```

### 运行命令

```bash
./matmul_example
```

预期输出：

```output
c=[19.000000, 22.000000, 43.000000, 50.000000]
```

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | 第一次正式发布。 |
