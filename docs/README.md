# 文档索引 <span style="float: right;"><a href="../README.md">项目首页</a></span>

本目录收录阿里平头哥 PPU 平台、开发工具和 Qwen3.5-2B 推理优化相关资料。

## 按需求查阅

| 需求 | 参考文档 |
| --- | --- |
| 配置 RAM 用户与阿里云 CLI | [aliyun/01_cli_ram.md](aliyun/01_cli_ram.md) |
| 连接 ACK、查询 PPU 节点、排查 Pod | [aliyun/02_ack_ppu.md](aliyun/02_ack_ppu.md) |
| 推送项目镜像、检查 NAS/CPFS | [aliyun/03_image_storage.md](aliyun/03_image_storage.md) |
| 搭建与验证 PPU 环境 | [ppu_platform/01_guide.md](ppu_platform/01_guide.md)、[ppu_sdk/01_overview_install.md](ppu_sdk/01_overview_install.md) |
| 部署 Qwen3.5-2B 推理 | [ppu_platform/02_holmes.md](ppu_platform/02_holmes.md) |
| 排查驱动安装、掉卡和 hang | [ppu_platform/03_driver.md](ppu_platform/03_driver.md) |
| 量化（FP8/INT8/MXFP4） | [ppu_sdk/08_acblas.md](ppu_sdk/08_acblas.md)、[ppu_sdk/06_math_api.md](ppu_sdk/06_math_api.md)、[ppu_sdk/02_tix_programming.md](ppu_sdk/02_tix_programming.md) |
| 剪枝与稀疏计算 | [ppu_sdk/09_acsparse.md](ppu_sdk/09_acsparse.md) |
| 降低 TTFT | [ppu_hggc/04_ppu_features.md](ppu_hggc/04_ppu_features.md)、[ppu_sdk/04_runtime_api.md](ppu_sdk/04_runtime_api.md)、[ppu_video/01_hgjpeg.md](ppu_video/01_hgjpeg.md) |
| 提升 decode 吞吐 | [ppu_sdk/15_ppu_smi_mps.md](ppu_sdk/15_ppu_smi_mps.md)、[ppu_sdk/08_acblas.md](ppu_sdk/08_acblas.md)、[ppu_sdk/03_hggc_samples.md](ppu_sdk/03_hggc_samples.md) |
| 编写与融合自定义 kernel | [ppu_hggc/02_core_programming.md](ppu_hggc/02_core_programming.md)、[ppu_sdk/02_tix_programming.md](ppu_sdk/02_tix_programming.md)、[ppu_sdk/05_driver_api.md](ppu_sdk/05_driver_api.md) |
| 管理显存与 KV cache | [ppu_hggc/04_ppu_features.md](ppu_hggc/04_ppu_features.md)、[ppu_sdk/05_driver_api.md](ppu_sdk/05_driver_api.md) |
| 分析性能与定位瓶颈 | [ppu_asight/01_asight_systems.md](ppu_asight/01_asight_systems.md)、[ppu_asight/02_asight_compute.md](ppu_asight/02_asight_compute.md) |
| 调试自定义算子 | [ppu_sdk/14_memcheck.md](ppu_sdk/14_memcheck.md)、[ppu_sdk/13_ppu_gdb.md](ppu_sdk/13_ppu_gdb.md)、[ppu_sdk/12_binary_utilities.md](ppu_sdk/12_binary_utilities.md) |
| 调整编译选项 | [ppu_sdk/10_hgcc.md](ppu_sdk/10_hgcc.md)、[ppu_sdk/11_hgrtc_jitlink.md](ppu_sdk/11_hgrtc_jitlink.md) |
| 优化多卡通信 | [ppu_pccl/01_pccl.md](ppu_pccl/01_pccl.md)、[ppu_pccl/02_deepep_bandwidth.md](ppu_pccl/02_deepep_bandwidth.md) |
| 加速图像预处理 | [ppu_video/01_hgjpeg.md](ppu_video/01_hgjpeg.md)、[ppu_video/02_hgpp.md](ppu_video/02_hgpp.md) |

## 分类索引

### 阿里云运维

| 文件 | 内容 |
| --- | --- |
| [aliyun/00_index.md](aliyun/00_index.md) | CLI、ACK/PPU 集群、ACR 镜像与存储操作索引 |
| [aliyun/01_cli_ram.md](aliyun/01_cli_ram.md) | CLI、RAM 凭证、Profile 与权限排查 |
| [aliyun/02_ack_ppu.md](aliyun/02_ack_ppu.md) | ACK、KubeConfig、RBAC、PPU 节点与 Pod 操作 |
| [aliyun/03_image_storage.md](aliyun/03_image_storage.md) | ACR 镜像及 NAS/CPFS 存储 |

### PPU 平台

| 文件 | 内容 |
| --- | --- |
| [ppu_platform/00_index.md](ppu_platform/00_index.md) | 平台资料索引 |
| [ppu_platform/01_guide.md](ppu_platform/01_guide.md) | 软件栈、环境安装和部署选型 |
| [ppu_platform/02_holmes.md](ppu_platform/02_holmes.md) | Holmes 推理引擎与模型部署 |
| [ppu_platform/03_driver.md](ppu_platform/03_driver.md) | 内核驱动、XID、ECC 与故障排查 |

### HGGC 编程指南

| 文件 | 内容 |
| --- | --- |
| [ppu_hggc/00_index.md](ppu_hggc/00_index.md) | HGGC 笔记与优化路线索引 |
| [ppu_hggc/01_intro.md](ppu_hggc/01_intro.md) | 编程模型、硬件模型与性能指引 |
| [ppu_hggc/02_core_programming.md](ppu_hggc/02_core_programming.md) | SIMT kernel、流、事件、内存与编译 |
| [ppu_hggc/03_advanced_programming.md](ppu_hggc/03_advanced_programming.md) | Driver API、模块加载、多设备与 P2P |
| [ppu_hggc/04_ppu_features.md](ppu_hggc/04_ppu_features.md) | Graph、内存池、协作组、IPC 与 VMM |
| [ppu_hggc/05_technical_reference.md](ppu_hggc/05_technical_reference.md) | 语言扩展、低精度类型、awmma 与硬件规格 |

### SAIL SDK

| 文件 | 内容 |
| --- | --- |
| [ppu_sdk/00_index.md](ppu_sdk/00_index.md) | SDK 手册总索引 |
| [ppu_sdk/01_overview_install.md](ppu_sdk/01_overview_install.md) | SDK 概览、版本说明与安装 |
| [ppu_sdk/02_tix_programming.md](ppu_sdk/02_tix_programming.md) | TIX 指令集与 Tensor Cell |
| [ppu_sdk/03_hggc_samples.md](ppu_sdk/03_hggc_samples.md) | HGGC 示例与性能微基准 |
| [ppu_sdk/04_runtime_api.md](ppu_sdk/04_runtime_api.md) | Runtime API |
| [ppu_sdk/05_driver_api.md](ppu_sdk/05_driver_api.md) | Driver API |
| [ppu_sdk/06_math_api.md](ppu_sdk/06_math_api.md) | 数学函数与低精度转换 |
| [ppu_sdk/07_acdnn.md](ppu_sdk/07_acdnn.md) | acDNN 深度学习算子与 Graph API |
| [ppu_sdk/08_acblas.md](ppu_sdk/08_acblas.md) | acBLAS GEMM 与 acblasLt |
| [ppu_sdk/09_acsparse.md](ppu_sdk/09_acsparse.md) | acSPARSE 稀疏矩阵计算 |
| [ppu_sdk/10_hgcc.md](ppu_sdk/10_hgcc.md) | hgcc 编译器选项 |
| [ppu_sdk/11_hgrtc_jitlink.md](ppu_sdk/11_hgrtc_jitlink.md) | 运行时编译与 JIT 链接 |
| [ppu_sdk/12_binary_utilities.md](ppu_sdk/12_binary_utilities.md) | 二进制分析工具 |
| [ppu_sdk/13_ppu_gdb.md](ppu_sdk/13_ppu_gdb.md) | PPU-GDB 调试 |
| [ppu_sdk/14_memcheck.md](ppu_sdk/14_memcheck.md) | 内存、竞态和同步检查 |
| [ppu_sdk/15_ppu_smi_mps.md](ppu_sdk/15_ppu_smi_mps.md) | PPU-SMI、MIG 与 MPS |

### 性能分析、通信和图像处理

| 目录 | 内容 |
| --- | --- |
| [ppu_asight/00_index.md](ppu_asight/00_index.md) | Asight Systems 与 Asight Compute |
| [ppu_pccl/00_index.md](ppu_pccl/00_index.md) | PCCL、DeepEP 与带宽测试 |
| [ppu_video/00_index.md](ppu_video/00_index.md) | hgJPEG 与 HGPP 图像处理 |

### 第三方算子参考

| 目录 | 内容 |
| --- | --- |
| [flagos_ppu/00_index.md](flagos_ppu/00_index.md) | FlagOS KernelGen 的 PPU Triton kernel、性能数据与技术报告 |

### 可运行版本

| 文件 | 内容 |
| --- | --- |
| [../submit/README.md](../submit/README.md) | 环境准备与运行方式 |
| [../submit/docs/TECHNICAL_REPORT.md](../submit/docs/TECHNICAL_REPORT.md) | 性能数据与优化方案 |
| [../submit/docs/CORRECTNESS.md](../submit/docs/CORRECTNESS.md) | 正确性边界与验证方法 |
