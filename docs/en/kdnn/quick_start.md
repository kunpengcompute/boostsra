# Quick Start

<!-- md-trans-meta sourceCommit=9d81a8d46ee090c5c20f76399a1388fa8d852f65 translatedAt=2026-12-17T08:58:34.403Z pushedAt=2026-12-18T11:07:09.483Z -->

This document provides a quick start example for KDNN. You need to follow the steps in [Installation Guide](./installation_guide.md) to complete the KDNN installation first.

## Matrix Multiplication Operator Calling Example

### Example Code

Create `matmul_example.cpp`:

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

### Compilation Command

```bash
g++ -O2 -std=c++17 matmul_example.cpp \
    -I/usr/local/kdnn/include \
    -L/usr/local/kdnn/lib/omp \
    -lkdnn -fopenmp \
    -Wl,-rpath,/usr/local/kdnn/lib/omp \
    -o matmul_example
```

### Run Command

```bash
./matmul_example
```

Expected output:

```output
c=[19.000000, 22.000000, 43.000000, 50.000000]
```

## Change History

| Version | Date | Description |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | This is the first official release. |
