# BoostSRA

<!-- md-trans-meta sourceCommit=a619bed9dfc6a32569f28e6d54ae69fbc47c2819 translatedAt=2026-12-15T08:58:34.403Z pushedAt=2026-12-17T01:07:09.483Z -->

## Project Introduction

### Overview

The BoostSRA suite aims to provide application-layer acceleration capabilities based on the Kunpeng platform for internet search, recommendation, and advertising (SRA) scenarios. Its components cover core retrieval algorithms for recall scenarios and model inference software framework optimizations for ranking scenarios.

### Architecture

![image.png](docs/en/figures/BoostSRA-architecture.png 'image.png')

## Community

[BoostSRA](https://www.hikunpeng.com/document/detail/en/SRA/overview/kunpengsra.html)

## Recall Algorithms

| Algorithm| Description| Repository Path|
| :---| :--- | :--- |
| KBest| Kunpeng Blazing-fast embedding similarity search thruster (KBest) is a proprietary, efficient graph-based retrieval algorithm. It is designed for large-scale embedding similarity search scenarios.| [KBest documentation](./docs/en/kbest/README.md)<br>**Only the documentation repository path is provided. The code repository will be released as open source at a later stage.**|
| KScaNN| Kunpeng Scalable Nearest Neighbors (KScaNN) is an inverted index-based vector retrieval algorithm that deeply optimizes index layout, algorithmic logic, and computing process to fully unlock the chip potential.| [KScaNN documentation](./docs/en/kscann/README.md)<br>**Only the documentation repository path is provided. The code repository will be released as open source at a later stage.**|
| KRL| Kunpeng Retrieval Library (KRL) is an operator library optimized for the Kunpeng platform to accelerate vector retrieval. KRL operators can be enabled to accelerate algorithms such as HNSW, PQFS, IVFPQ, and IVFPQFS—implemented in the open-source Facebook AI Similarity Search (Faiss) library.| [KRL documentation](./docs/en/krl/README.md)<br>**Only the documentation repository path is provided. The code repository will be released as open source at a later stage.**|
| KVecTurbo| KVecTurbo is a proprietary vector retrieval acceleration component and can work with the openGauss vector database. It quantizes and compresses high-dimensional vectors to quickly obtain the near neighbors of a query. In addition, KVecTurbo uses the SIMD instructions to accelerate distance calculation for multidimensional Nearest Neighbor Search (NNS).|[KVecTurbo](https://gitcode.com/boostkit/kvecturbo) |
| gd-hnsw| gd-hnsw is a global distributed retrieval algorithm for the Kunpeng ARM architecture. Unlike traditional sharded retrieval, where each shard searches independently and the results are then merged, which multiplies the total computation, gd-hnsw builds a single global HNSW graph over all data and stores it by shard while preserving cross-shard graph edges. It leverages the high-bandwidth, low-latency remote memory access of the Lingqu unified bus to enable distributed global retrieval, reducing computation and improving throughput.|[gd-hnsw](https://gitcode.com/boostkit/gd-hnsw) |

## Recall Algorithm Extensions

| Algorithm| Description| Repository Path|
| :---| :--- | :--- |
| PforDelta extension| Engineered for the recall pipeline, it uses Kunpeng SIMD instructions to accelerate decompression of inverted index lists compressed with PForDelta.| <ul><li>[Source code repository](https://github.com/diegocaro/compression)</li><li>[Extension repository](https://gitcode.com/boostkit/knewpfordelta)</li></ul> |
| hnswlib extension| Optimized for Kunpeng processors, it supports FP16 data type through vectorization and leverages optimization policies such as prefetching and instruction rescheduling.| <ul><li>[Source code repository](https://github.com/nmslib/hnswlib)</li><li>[Extension repository](https://gitcode.com/boostkit/hnswlib)</li></ul> |
| Faiss extension| Tailored to the Kunpeng architecture, it integrates vectorization, dimension-interleaved lookup and accumulation, and vector filtering and compression.| <ul><li>[Source code repository](https://github.com/facebookresearch/faiss/releases/tag/v1.8.0)</li><li>[Extension repository](https://gitcode.com/boostkit/faiss)</li></ul> |
| RaBitQ extension| It adapts the RaBitQ algorithm to the ARM 64-bit (AArch64) architecture, introducing FP16 precision optimization, NEON SIMD vectorization, assembly-level Lookup Table (LUT) acceleration, Spilling with Orthogonality-Amplified Residuals (SOAR) vector allocation, and ML-based adaptive nprobe.| <ul><li>[Source code repository](https://github.com/gaoj0017/RaBitQ)</li><li>[Extension repository](https://gitcode.com/boostkit/rabitq)</li></ul> |
| DiskANN extension| It adapts the DiskANN algorithm to the ARM 64-bit (AArch64) architecture, introducing multiple performance optimizations such as NEON SIMD vectorization, data layout optimization (adjacency list resident in memory), asynchronous I/O pipelining, and refined queue reduction.| <ul><li>[Source code repository](https://github.com/microsoft/DiskANN/releases/tag/0.7.0)</li><li>[Extension repository](https://gitcode.com/boostkit/diskann)</li></ul> |
| vsag extension| It adapts the vsag algorithm to the ARM 64-bit (AArch64) architecture, introducing core optimizations such as RaBitQ 4-bit lookup, pooling and reuse of Computer objects in the preprocessing stage, BFS-order base-set reordering, and SQ8 and SQ8 Uniform batch4 distance computation.| <ul><li>[Source code repository](https://github.com/antgroup/vsag)</li><li>[Extension repository](https://gitcode.com/boostkit/vsag)</li></ul> |

## Real-time Inference Extensions

| Algorithm| Description| Repository Path|
| :---| :--- | :--- |
| EmbeddingLookup extension| It reduces the lookup latency in the core modules of real-time recommendation systems through key techniques such as compiler option tuning, spinlock optimization, memory alignment optimization, and ARM SIMD vectorization.| <ul><li>[Source code repository](https://github.com/bytedance/monolith)</li><li>[Extension repository](https://gitcode.com/boostkit/monolith)</li></ul>|

## Ranking Inference

| Algorithm| Description| Repository Path|
| :---| :--- | :--- |
| KDNN| Based on the microarchitecture features of the Kunpeng processor, Kunpeng Deep Neural Network Library (KDNN) enhances the performance of core DNN operators through vectorization, assembly-level optimizations, and algorithmic improvements.| [KDNN documentation](./docs/en/kdnn/README_en.md)<br> **Only the documentation repository path is provided. The code repository will be released as open source at a later stage.**|
| ANNC| Accelerated Neural Network Compiler (ANNC) speeds up neural network computing. It accelerates inference for recommendation systems and foundation models by optimizing computational graphs, generating and integrating high-performance fused operators, and applying efficient code generation and optimization. In addition, ANNC works with popular open-source inference frameworks.| [ANNC repository](https://gitee.com/src-openeuler/ANNC)|

## Ranking Inference Extensions

| Algorithm| Description| Repository Path|
| :---| :--- | :--- |
| TensorFlow extension| Optimized the TensorFlow framework for the Kunpeng platform, including native TensorFlow (TF) operator optimizations.| <ul><li>[Source code repository](https://github.com/tensorflow/tensorflow)</li><li>[Extension repository](https://gitcode.com/boostkit/tensorflow)</li></ul>|
| TensorRT-LLM extension| It includes features such as operator optimizations, memory access optimizations, and parameter configuration features.| <ul><li>[Source code repository](https://github.com/NVIDIA/TensorRT-LLM)</li><li>[Extension repository](https://gitcode.com/boostkit/tensorrt-llm)</li></ul>|
| ONNX Runtime extension| It includes performance optimizations in graph fusion, operator execution, operator scheduling, and other areas.| <ul><li>[Extension repository](https://gitcode.com/boostkit/onnxruntime)</li></ul>|

## Tools

### Benchmark

[SRA benchmark](https://gitcode.com/boostkit/sra_benchmark): includes the ranking inference performance benchmarks for multiple models, such as DLRM and Wide & Deep.

## Documents

Kunpeng BoostKit for SRA [Feature List](https://www.hikunpeng.com/document/detail/en/SRA/overview/kunpengsra.html).

## Discussions

If you encounter any issues, join the [discussion](https://gitcode.com/BoostKit/BoostSRA/discussions) and contact us.

## License Agreement

By using the source code and its accompanying software, you acknowledge that you have read, understood, and agreed to be bound by the terms and conditions of the software license agreement.
