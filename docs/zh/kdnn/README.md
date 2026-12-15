# KDNN介绍

简体中文|[English](../../en/kdnn/README_en.md)

本文档介绍KDNN（Kunpeng Deep Neural Network Library，鲲鹏深度神经网络算子库），提供KDNN的功能特性、版本更新、兼容性信息及学习文档指引，适用于需要在鲲鹏平台上使用深度神经网络算子的开发者。

## 最新消息

- \[2026-12-30]：KDNN新增支持MultiHead Attention（MHA，多头注意力）算子实现。
- \[2026-09-30]：KDNN新增SparseGemm线程池并行支持，新增MatMul的小规模场景专用实现，新增BNorm/Pooling/PReLU/Reduction/Sum/Concat等算子的NEON实现。
- \[2026-03-30]：KDNN新增基于MMLA指令的s8/u8数据类型MatMul实现；支持Post-ops（后处理操作）；支持FusedMatMul融合算子。
- \[2025-12-30]：KDNN新增MatMul的NEON实现，新增支持MatMul的自定义线程池模式，新增Group Normalization、SparseGemm深度神经网络算子的鲲鹏平台支持。
- \[2025-06-30]：KDNN新增Pool、Batch Normalization、Local Response Normalization、Reduction、PReLU、Binary、RNN深度神经网络算子的鲲鹏平台支持。新增支持鲲鹏920新型号处理器。
- \[2024-12-30]：KDNN新增reorder、resampling、concat、shuffle 4个深度神经网络算子的鲲鹏平台支持。

## 项目介绍

KDNN（Kunpeng Deep Neural Network Library）是基于鲲鹏平台优化的高性能神经网络算子库，主要由C/C++、汇编语言实现。
KDNN仅适用于鲲鹏系列处理器。
为获得最优性能，KDNN接口内部不做完整入参校验，入参合法性由调用方业务来保证。

**应用场景<a name="section1957994882217"></a>**

KDNN主要在以下场景中使用：

- 深度学习加速：图像分类、目标检测和分割、自然语言处理、推荐系统
- HPC：气象、生命科学、制造、教育科研
- 大数据：机器学习算法

## 版本说明

关于KDNN的版本更新情况请参见《<a href="release_notes.md">版本说明书</a>》。

## 兼容性信息

为保证您可以顺利安全地使用KDNN，请确保所使用的环境信息在已验证环境范围内。

**表 1**  KDNN已验证环境

<a name="table7471331132318"></a>

| 组件 | 操作系统 | CPU类型 | 编译器 | 构建工具 | Python解释器 |
| --- | --- | --- | --- | --- | --- |
| KDNN | openEuler 22.03 LTS SP3 | 鲲鹏920 7270Z/7280Z处理器 | GCC 10.3.1 | CMake 3.22.0 | Python 3.9.21 |
| KDNN | openEuler 22.03 LTS SP4<br>内核版本高于5.10.0-228.0.0.127 | 鲲鹏950 7592C处理器 | GCC 12.3.1/毕昇 4.2.0 | CMake 3.22.0 | Python 3.9.21 |

## 学习文档

<a name="table11320174415582"></a>

| 学习文档名称 | 内容简介 |
| --- | --- |
| 《[版本说明书](release_notes.md)》 | 提供KDNN每个发布版本的基础信息和特性更新信息。 |
| 《[快速入门](quick_start.md)》 | 提供KDNN快速入门指导。 |
| 《[安装指南](installation_guide.md)》 | 提供KDNN编译安装的详细指导。 |
| 《[API参考](api_reference.md)》 | 提供KDNN提供的API接口定义、接口说明、接口调用示例等。 |
| 《[最佳实践](best_practices.md)》 | 提供KDNN使用的实践案例。 |

## 免责声明

**致本项目使用者**

- 本项目仅供调试和开发之用，使用者需自行承担使用风险，并理解以下内容：
  - 数据处理及删除：用户在使用本工具过程中产生的数据属于用户责任范畴。建议用户在使用完毕后及时删除相关数据，以防信息泄露。
  - 数据保密与传播：使用者了解并同意不得将通过本工具产生的数据随意外发或传播。对于由此产生的信息泄露、数据泄露或其他不良后果，本工具及其开发者概不负责。
  - 用户输入安全性：用户需自行保证输入的命令行的安全性，并承担因输入不当而导致的任何安全风险或损失。对于输入命令行不当所导致的问题，本工具及其开发者概不负责。

- 免责声明范围：本免责声明适用于所有使用本工具的个人或实体。使用本工具即表示您同意并接受本声明的内容，并愿意承担因使用该功能而产生的风险和责任，如有异议请停止使用本工具。
- 在使用本工具之前，请**谨慎阅读并理解以上免责声明的内容**。对于使用本工具所产生的任何问题或疑问，请及时联系开发者。

**致数据所有者**

如果您不希望您的模型或数据集等信息在本项目中被提及，或希望更新本项目有关的描述，请在GitCode提交issue，我们将根据您的issue要求删除或更新您相关描述。衷心感谢您对本项目的理解和贡献。

## License

本项目的文档适用CC-BY 4.0许可证，具体请参见[LICENSE](LICENSE)文件。

## 贡献声明

欢迎大家为社区做贡献，如果使用过程中有任何问题/建议，或者需要反馈特性需求和bug报告，可以提交[Issues](https://gitcode.com/boostkit/community/blob/master/docs/contributor/issue-submit.md)联系我们，具体贡献方法可参考《[贡献指南](https://gitcode.com/boostkit/community/blob/master/docs/contributor/contributing.md)》。同时也欢迎大家在[讨论专区](https://gitcode.com/boostkit/community/discussions)展开讨论交流。感谢您的支持。

## 致谢

感谢来自社区的每一个PR，欢迎贡献KDNN！
