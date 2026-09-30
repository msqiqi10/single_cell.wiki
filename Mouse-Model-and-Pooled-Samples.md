# 小鼠模型与混样（Mouse Model and Pooled Samples）

> 每个样本标签由 3 只小鼠混合而成：每组只有 n=1 个 pool。

## 定义

“混样”（pooling）指把多只动物的细胞混在一起测序。这节省成本，但个体差异无法被拆分：一个 pool 只算一个生物学观测。

## CS 类比

相当于把 3 台机器的日志合并成一份再做统计：你无法再估计机器之间的方差。

## 常见误读与注意

- 随机拆细胞或 QC 重抽样不能产生动物重复（`iNKT_by_date/2026-09-25/results/README.md` 第 7 节，引 Squair 等 2021）。

## 在本项目中

- 每个标签由 3 只小鼠混合（`iNKT_by_date/2026-09-25/README.md`）。
- 每个 tissue×condition 只有一个样本 → 没有独立动物重复（`docs/audits/inkt_pipeline_stage_by_stage_walkthrough.md` 开篇）。
- 样本设计登记表：`iNKT_by_date/2026-09-25/results/existing_evidence/sample_design_registry.csv`。
- 数据本身没有给出：pool 与动物的对应关系、跨组织是否取自同一批动物、批次与时间点。

## 相关概念

- [[伪重复与 n=1（Pseudoreplication, Why Cell-level p-values Are Not Animal-level Evidence）|Pseudoreplication-and-n-equals-1]] — 把同一个 pool 里的几千个细胞当作独立重复，会让 p 值虚高；本项目每组只有 n=1 个 pool。
- [[白血病 CML / AML 与 “T2” 条件（Leukemia, CML, AML and T2）|Leukemia-CML-AML-and-T2]] — T2 = 肿瘤条件；本项目文件没有说明 T2 具体对应哪种白血病，只能说是 tumour。
- [[批次效应与 Harmony 整合（Batch Effect, Harmony, Integration）|Harmony-and-Batch-Integration]] — 批次效应是技术带来的系统偏差；Harmony 把不同批次的细胞在低维空间“对齐”。
