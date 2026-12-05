# BoostSRA鲲鹏搜推广使能套件

## 项目介绍

### 概述

鲲鹏BoostKit搜推广使能套件旨在为互联网搜索、推荐、广告业务场景提供基于鲲鹏平台的应用层加速能力，组件涵盖召回场景核心检索算法、排序场景模型推理软件框架优化。

### 架构图

![image.png](./docs/zh/figure/BoostSRA架构图.png 'image.png')

## 社区

[鲲鹏BoostKit搜推广使能套件页](https://www.hikunpeng.com/developer/boostkit/sra)

## 召回算法

| 算法名称 | 描述 | 仓库路径 |
| :---| :--- | :--- |
| KBest召回算法 | Kunpeng Blazing-fast embedding similarity search thruster，是鲲鹏自研的高性能图检索算法，专为大规模嵌入相似性搜索场景设计。 | [KBest文档](./docs/zh/kbest/README.md)<br>**仅提供文档仓路径，代码仓待开源。** |
| KScaNN召回算法 | Kunpeng Scalable Nearest Neighbors，鲲鹏向量检索算法，基于倒排索引，结合鲲鹏架构深度优化索引布局和算法流程，充分挖掘芯片潜力形成的向量检索算法。 | [KScaNN文档](./docs/zh/kscann/README.md) <br>**仅提供文档仓路径，代码仓待开源。** |
| KRL鲲鹏检索算子库 | Kunpeng Retrieval Library，鲲鹏检索算子库，基于鲲鹏平台优化的用于加速向量检索的算子库，KRL可通过替换算子的形式对faiss原生的HNSW、PQFS、IVFPQ和IVFPQFS等算法进行加速。 | [KRL文档](./docs/zh/krl/README.md)<br>**仅提供文档仓路径，代码仓待开源。** |
| KVecTurbo召回向量检索加速组件 | KVecTurbo是鲲鹏自研的向量检索加速组件，可对接openGauss向量数据库使用。KVecTurbo通过将高维向量量化压缩，快速获取query的近邻，同时使用SIMD指令集加速距离计算，用于多维向量最近邻搜索。 |[KVecTurbo](https://gitcode.com/boostkit/kvecturbo) |
| gd-hnsw分布式检索算法 | gd_hnsw是一个面向鲲鹏ARM架构的全局分布式检索算法。相较于传统分片检索的方式（各分片独立检索再汇聚，总计算量随之放大），该算法在全部数据上构建一张HNSW全局图再按分片存储，保留跨分片图边；利用灵衢统一总线的高带宽、低时延远端内存访问能力实现分布式全局检索，减少计算量提升吞吐。 |[gd_hnsw](https://gitcode.com/boostkit/gd_hnsw) |

## 召回算法扩展

| 算法名称 | 描述 | 仓库路径 |
| ---| --- | --- |
| Pfordelta扩展 | 基于鲲鹏SIMD指令集的召回场景倒排索引PForDelta解压缩加速优化。 | <ul><li>[源码仓](https://github.com/diegocaro/compression)</li><li>[扩展仓](https://gitcode.com/boostkit/knewpfordelta)</li></ul> |
| hnswlib扩展 | hnswlib召回算法鲲鹏亲和优化，包含通过向量化技术实现FP16高效支持，应用了预取与指令重排等优化策略。 | <ul><li>[源码仓](https://github.com/nmslib/hnswlib) </li><li>[扩展仓](https://gitcode.com/boostkit/hnswlib)</li></ul> |
| Faiss扩展 | Faiss检索引擎鲲鹏亲和优化，包含向量化、维度交织查表累加及向量过滤压缩等关键技术。 |<ul><li>[源码仓](https://github.com/facebookresearch/faiss/releases/tag/v1.8.0)</li><li>[扩展仓](https://gitcode.com/boostkit/faiss)</li></ul> |
| RaBitQ扩展 | RaBitQ算法扩展至ARM64（AArch64）架构，引入FP16精度优化、NEON SIMD向量化、汇编级LUT加速、SOAR溢出向量分配、ML自适应nprobe等多项性能优化。 | <ul><li>[源码仓](https://github.com/gaoj0017/RaBitQ)</li><li>[扩展仓](https://gitcode.com/boostkit/rabitq)</li></ul> |
| DiskANN扩展 | DiskANN算法扩展至ARM64（AArch64）架构，引入NEON SIMD向量化、数据布局优化（邻接表驻留内存）、异步IO流水化、精排队列缩减等多项性能优化。 | <ul><li>[源码仓](https://github.com/microsoft/DiskANN/releases/tag/0.7.0)</li><li>[扩展仓](https://gitcode.com/boostkit/diskann)</li></ul> |
| vsag扩展 | vsag算法扩展至ARM64（AArch64）架构，引入RaBitQ 4bit查表、预处理阶段Computer对象池化复用、BFS图序底库重排、SQ8和SQ8 Uniform batch4距离计算等核心优化。 | <ul><li>[源码仓](https://github.com/antgroup/vsag)</li><li>[扩展仓](https://gitcode.com/boostkit/vsag)</li></ul> |

## 在线推理扩展

| 算法名称 | 描述 | 仓库路径 |
| --- | --- | --- |
| EmbeddingLookup扩展 | 通过编译选项调优、自旋锁优化、内存对齐优化及 ARM SIMD 向量化改造等关键技术，降低实时推荐系统核心模块查表延迟。 | <ul><li>[源码仓](https://github.com/bytedance/monolith)</li><li>[扩展仓](https://gitcode.com/boostkit/monolith)</li></ul> |

## 排序推理

| 算法名称 | 描述 | 仓库路径 |
| --- | --- | --- |
| KDNN算子库 | Kunpeng Deep Neural Network Library，鲲鹏深度神经网络算子库，结合鲲鹏处理器微架构特性，通过向量化、汇编、算法优化等手段，提升DNN核心算子性能。 | [KDNN文档](docs/zh/kdnn/README.md) <br> **仅提供文档仓路径，代码仓待开源。** |
| ANNC编译器 | ANNC（Accelerated Neural Network Compiler）是专注于加速神经网络计算的编译器，聚焦于通过计算图优化，高性能融合算子生成和对接技术以及高效代码生成和优化能力，加速推荐和大模型的推理性能，支持主流开源推理框架接入。 | [ANNC编译器仓](https://gitee.com/src-openeuler/ANNC) |

## 排序推理扩展

| 算法名称 | 描述 | 仓库路径 |
| --- | --- | --- |
| TensorFlow扩展 | TensorFlow框架鲲鹏亲和优化，包含TF原生算子优化等特性。 | <ul><li>[源码仓](https://github.com/tensorflow/tensorflow)</li><li>[扩展仓](https://gitcode.com/boostkit/tensorflow)</li></ul> |
| TensorRT-LLM扩展 | 包含算子优化、访存优化、参数配置等特性。 | <ul><li>[源码仓](https://github.com/NVIDIA/TensorRT-LLM)</li><li>[扩展仓](https://gitcode.com/boostkit/tensorrt-llm)</li></ul> |
| Onnxruntime扩展 | 包含图融合、算子执行、算子调度等方面的性能优化。 | <ul><li>[扩展仓](https://gitcode.com/boostkit/onnxruntime)</li></ul> |

## 工具

### Benchmark

[搜推模型推理性能Benchmark](https://gitcode.com/boostkit/sra_benchmark)：包含DLRM、Wide & Deep等多个模型的排序推理性能Benchmark。

## 文档

鲲鹏BoostKit搜推广使能套件[特性列表](https://www.hikunpeng.com/document/detail/zh/SRA/overview/kunpengsra.html)。

## 讨论

如果发现问题，请进入[讨论](https://gitcode.com/BoostKit/BoostSRA/discussions)与我们联系。

## 许可协议

使用本领域源码及其附带软件，即视为您已阅读、理解并同意相关软件许可协议条款与条件的约束。
