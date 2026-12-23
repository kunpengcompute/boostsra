# Release Notes

<!-- md-trans-meta sourceCommit=9d81a8d46ee090c5c20f76399a1388fa8d852f65 translatedAt=2026-12-17T08:58:34.403Z pushedAt=2026-12-18T11:07:09.483Z -->

## Change History

| Version | Date | Description |
| ---------- | -------- | -------- |
| 01 | 2026-12-30 | This is the first official release. |

## Version Mapping

### Product Version

<a name="table62675726"></a>

| Item | Content |
| --- | --- |
| Product Name | Kunpeng BoostKit |
| Product Version | 26.3.0 |
| Software Name | KDNN |
| Software Package Version | V3.3.0 |

### OS, Compiler, and CPU

**Table 1** Verified environments for KDNN<a id="verified-environments-for-kdnn"></a>

<a name="table59918346913"></a>

| Component | OS | CPU | Compiler | Build Tool | Python Interpreter |
| --- | --- | --- | --- | --- | --- |
| KDNN | openEuler 22.03 LTS SP3 | New Kunpeng 920 processor model | GCC 10.3.1 | CMake 3.22.0 | Python 3.9.21 |
| KDNN | openEuler 22.03 LTS SP4<br>Kernel version later than 5.10.0-228.0.0.127 | Kunpeng 950 processor | GCC 12.3.1/BiSheng 4.2.0 | CMake 3.22.0 | Python 3.9.21 |

### Virus Scan Results

The software packages, release documents, and product documents have been scanned by antivirus software, and no virus is found. The virus scan results are as follows.

----------- SCAN SUMMARY -----------
Known viruses: 3628071
Engine version: 1.0.9
Scanned directories: 0
Scanned files: 1
Infected files: 0
Data scanned: 32.87 MB
Data read: 10.29 MB (ratio 3.20:1)
Time: 22.686 sec (0 m 22 s)
Start Date: 2026:10:08 21:20:51
End Date: 2026:10:08 21:21:13

## V3.3.0

### Change Description

**New Features**

| Feature | Description |
| --- | --- |
| KDNN | Added the MultiHead Attention operator optimization implementation. |

### Resolved Issues

None

### Known Issues

None

## V3.2.0

### Change Description

**New Features**

| Feature | Description |
| --- | --- |
| KDNN | Added SparseGemm thread pool parallelism support.<br>Added a small-matrix GEMM optimization implementation.<br>Continuously optimized the performance of MatMul, convolution, and related operators on the Kunpeng platform. |

### Resolved Issues

None

### Known Issues

None

## V3.1.0

### Change Description

**New Features**

| Feature | Description |
| --- | --- |
| KDNN | Added MatMul implementation for s8/u8 data types based on MMLA instructions.<br>Added support for Post-ops (post-processing operations).<br>Added support for the FusedMatMul fused operator. |

### Resolved Issues

None

### Known Issues

None

## V3.0.0

### Change Description

**New Features<a name="section11862975"></a>**

<a name="table41916133"></a>

| Feature | Description |
| --- | --- |
| KDNN | Added NEON implementation for MatMul.<br>Added support for the custom thread pool mode of MatMul.<br>Added Kunpeng platform support for Group Normalization and SparseGemm deep neural network operators. |

### Resolved Issues

None

### Known Issues

None

## V2.0.0

### Change Description

**New Features<a name="section11862975"></a>**

<a name="table41916133"></a>

| Feature | Description |
| --- | --- |
| KDNN | Added Kunpeng platform support for Pool, Batch Normalization, Local Response Normalization, Reduction, PReLU, Binary, and RNN deep neural network operators.<br>Added support for the new Kunpeng 920 processor model. |

### Resolved Issues

None

### Known Issues

None

## V1.1.0

### Change Description

**New Features<a name="section11862975"></a>**

<a name="table41916133"></a>

| Feature | Description |
| --- | --- |
| KDNN | Added Kunpeng platform support for four deep neural network operators: reorder, resampling, Concat, and Shuffle. |

### Resolved Issues

None

### Known Issues

None

## V1.0.0

### Change Description

**New Features<a name="section11862975"></a>**

<a name="table41916133"></a>

| Feature | Description |
| --- | --- |
| KDNN | Added Kunpeng platform support for seven deep neural network operators. |

### Resolved Issues

None

### Known Issues

None

## Related Documentation

### V3.3.0 Documentation

<a name="table41916133"></a>

| Document Name | Description | Delivery Method |
| --- | --- | --- |
| Release Notes | Provides KDNN version release information. | Open-source repository |
| KDNN Quick Start | Provides guidance for getting started with KDNN. | Open-source repository |
| KDNN Installation Guide | Describes how to install and deploy KDNN. | Open-source repository |
| KDNN API Reference | Provides definitions, descriptions, and calling examples of KDNN APIs. | Open-source repository |
| KDNN Best Practices | Provides best practices of using KDNN. | Open-source repository |

### Obtaining Documentation

Visit the [open-source repository](./README_en.md) to view or download related documents.
