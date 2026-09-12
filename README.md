# PPU Qwen3.5 推理优化

本项目面向单张阿里平头哥 810E PPU，实现并优化基于 Qwen3.5-2B 的 VLM 推理。基准测试采用单样本输入且不启用 batch。

## 项目内容

- [submit/](submit/)：可运行版本，包含基准测试入口、模型 wrapper、推理引擎源码闭包和技术报告。
- [docs/](docs/)：PPU 平台、SDK、HGGC、性能分析、通信、图像处理及云端运维笔记。
- [完整文档索引](docs/README.md)：按使用场景和主题查阅全部文档。

## 获取项目

```bash
git clone https://github.com/Xavier-86/ppu-qwen35.git
cd ppu-qwen35
git lfs pull
```

模型权重与 MMBench TSV 数据不随仓库分发，准备方式和运行命令见 [submit/README.md](submit/README.md)。

## 性能参考

项目默认配置在单张 810E 上运行公开 MMBench 数据：

| 数据集 | 平均 TTFT | 平均 decode 吞吐 | 准确率 |
| --- | ---: | ---: | ---: |
| MMBench dev EN | 27.628 ms | 594.200 tok/s | 79.9702% |
| MMBench dev CN | 27.990 ms | 401.827 tok/s | 84.0159% |

完整测试口径、优化方案和复现信息见 [技术报告](submit/docs/TECHNICAL_REPORT.md)。
