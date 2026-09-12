# 正确性边界与验证方法

本文说明项目的接口契约、实现边界和回归验证方法。各项优化的实现细节与性能数据见 [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md)。

## 一、接口契约

- 项目入口为 `evaluation_wrapper.py`，推理引擎源码闭包位于 `rapid_reasoning/`。
- `VLMModel.generate_with_metrics` 保留既定接口签名，返回 `GenerationResult(text, token_count, ttft_seconds, elapsed_seconds, meta)`。
- `benchmark_public.py` 支持 `--backend sglang` 和可选的 `--develop` 进度条；答案解析兼容选项字母外层的 Markdown 强调与代码标记。
- 样本加载顺序、生成参数（`max_new_tokens=256, temperature=0.0`）、指标统计和准确率计算逻辑保持一致。

## 二、实现边界

项目采用以下工程约束：

- 使用 `Qwen3.5-2B` BF16 权重，不量化、不蒸馏、不替换；投机解码仅使用 checkpoint 自带的 MTP 草稿头。
- 数据集只读使用，不跳过或筛选样本，不按 sample ID、题号、图片哈希、题干哈希或数据集路径查表。
- 推理过程完全在本地运行，不调用外部模型、API、搜索或远程推理服务。
- 准确率与性能由同一进程、同一策略和同一次运行产生。
- `token_count`、`ttft_seconds` 和 `elapsed_seconds` 均来自真实生成过程；若触发输出有效性兜底，首次生成与补答的 token 数和墙钟时间合并计量。
- 无跨进程或跨次运行的持久化推理缓存。CUDA Graph 在引擎启动时于内存中重新捕获，自适应链深统计随进程退出销毁。
- 项目不依赖环境中同名的外部 SGLang 包；`runtime_manifest.json` 固定源码闭包的来源、版本和哈希。

## 三、主要优化范围

| 优化点 | 工程范围 |
| --- | --- |
| PPU 版 SGLang 精简树 | 推理后端与模型加载 |
| Decode CUDA Graph、ViT 桶化图、EXTEND prefill 图、联合投机图 | 图捕获与静态图优化 |
| Triton 融合 kernel、projection GEMV 专用化 | 自定义算子与矩阵计算优化 |
| KV/Mamba 状态池固定与复用 | KV cache 布局和内存复用 |
| MTP 自投机解码与自适应链深 | prefill/decode 路径优化 |
| 图像处理快速路径、device-memory IPC ring、fused patchify | 多模态预处理优化 |

## 四、验证方法

每项优化合入前执行与风险相匹配的验证：

- 对公开数据集逐题比较 `question_id / parsed_answer / correct / token_count / validation_errors` 五字段签名。
- 比较图捕获路径与 eager 路径的 greedy logits 和 Mamba 状态。
- 使用 `torch.equal` 验证融合 kernel，按 eager 数值语义复现 BF16 舍入。
- 对链深类改动核对正确题数和 validation 结果，并结合 `SGLANG_CHAIN2_STATS=1` 与 `SGLANG_MTP_FORCE_EXTRA` 分析运行时接受率。
- 对 BF16 near-tie 引起的合法 token 流分叉单独记录，确认总体正确性指标不发生系统性退化。

运行以下命令检查源码闭包的完整性和模块来源：

```bash
python project_check.py
```
