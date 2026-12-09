# Transfer Learning Reproduction — Preparation

《Statistical Mechanics of Transfer Learning in Fully Connected Networks in the Proportional Limit》完整论文复现的准备阶段材料。论文：Physical Review Letters 134, 177301 (2025)，DOI：https://doi.org/10.1103/PhysRevLett.134.177301 。本项目为独立重实现，不是作者代码库。

## 范围与状态

准备阶段已完成文献核对、核心公式登记与修正、数据和实验参数规格、公式到算法映射、六组主图实验规格、验收标准、风险登记与分阶段执行计划。31项小规模数学检查的历史结果及验证脚本见 docs/validation。准备验收不等于论文复现成功，尚未完成全论文正式实验。文档中保留历史决策与后续交接记录，来源与未决项以各登记表为准。

## 阅读顺序

1. [准备报告](docs/preparation_report.md)
2. [公式登记](docs/formula_registry.md) 与 [公式修正](docs/formula_corrections.md)
3. [数据规范](docs/dataset_specification.md)、[实验参数](docs/experiment_parameters.md) 与 [版本差异](docs/version_differences.md)
4. [算法规格](docs/formula_to_algorithm.md)、[实验规格](docs/experiment_specification.md) 与 [配置及依赖](docs/config_specification.md)
5. [验收标准](docs/acceptance_criteria.md)、[风险与未决项](docs/risks_and_open_questions.md) 与 [最终准备决策](docs/final_preparation_decisions.md)
6. [验证记录](docs/validation/README.md) 与 [文档索引](docs/README.md)

## 复跑准备阶段数学检查

```sh
uv venv --python 3.12.16 .venv
uv pip sync --python .venv/bin/python requirements.lock
.venv/bin/python docs/validation/verify_preparation.py
```

脚本重写 docs/validation/results.json；已归档结果来自原准备阶段。这里只验证小规模代数、数值及抽样关系，不证明正式尺寸鞍点分支、Replica Symmetry 或完整实验结论。

## 文献与独立实现

文献获取入口及原始文件指纹见 [references](references/README.md)。本仓库不再分发论文全文PDF和全文提取文本；历史文档中的本地文献路径需自行取得原文件后补齐。公式修正属于本项目独立推导，不是官方勘误。

小项目的实际代码、CHMM采样诊断与阶段报告单独发布于：https://github.com/Annnnnna11/chmm-transfer-learning-reproduction 。本仓库不包含该实现和采样权重。历史进度中提到的小项目链接应到上述仓库查看。
