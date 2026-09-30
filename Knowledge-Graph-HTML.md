# 交互式知识图谱 HTML（Knowledge Graph, KG; interactive HTML）

> 呈现形式：可点击的网络，节点大小 = 显著性，颜色 = 功能组，点开能看到基因。

## 定义

知识图谱（knowledge graph, KG）在本项目里指把术语（GO/KEGG）、功能组、基因和 DE 结果连成可交互的网络（HTML 文件），让合作者自己点击探索。

## CS 类比

≈ 前端仪表盘：节点/边是数据，点击是查询。

## 常见误读与注意

- 必须能追溯：功能组 → 原始条目 → 贡献基因 → 组织/簇/条件效应。

## 在本项目中

- 设计要点：节点大小 = −log10 p，颜色 = 功能组；点击节点 highlight 其邻居和边（静态图过于错综复杂）；可选边的类型/颜色；展开到基因层面，重叠基因加星或红色边框；同时给表达图与网络图；表格含统计和边数、被注释的边数；可用 GO BP、GO MF、KEGG。
- 早期本地网页版不能拖拽、看不到边连到哪个节点，因此重新生成。
- **混合网络的两条线：**
  1. 本项目的通路/基因网络浏览器：`iNKT_by_date/2026-09-30/drilldown/html/inkt_network_explorer.html`（`results/html/` 仍为空），见 [[交互式网络浏览器（Pathway Network Explorer HTML）|Pathway-Network-Explorer-HTML]]。
  2. GOLDEN 论文（补充材料）的 14 个 KG 页面：点击节点后该节点及直接邻居保持原色、其余节点和边淡化，相连边加粗；点击空白处或按 Esc 恢复；右侧面板按证据通道（gene overlap / in the same study with published PMID / shared GO BP）分组列出邻居，可跳转；悬停节点显示名称、区域和度，悬停边显示证据通道与两端节点。颜色、曲率、图例、节点/边数量与此前静态版一致。邻居/度按当前显示的边计算（GO BP 默认 top 100）。需联网加载 vis-network。新压缩包 `archive/2026-09-30/Supplement_S4_and_KGs_20260930.zip`。
- 已有节点/边/模块证据表：`iNKT_by_date/2026-09-25/results/network/annotated_nodes.csv`、`iNKT_by_date/2026-09-25/results/tables/module_gene_evidence.csv.gz`。

## 相关概念

- [[术语网络（Term Network: nodes = terms, edges = shared genes）|Term-Network]] — 把每个显著 GO 术语当作节点，术语之间共享的基因当作边，得到一张功能关系图。
- [[图中的富集分数：−ln p 与 −log10 q（Enrichment Scores in Figures）|Enrichment-Scores-in-Figures]] — 不同图用了不同的“分数”：旧图 −ln(名义 p)，新 GO 气泡图 −log10(BH q)，GSEA 图用带符号 NES。
- [[候选基因被 GO 覆盖了多少（Candidate Coverage by GO）|Candidate-Coverage-by-GO]] — 输入了多少基因，图上只展示了多少，还有多少没被任何显著条目覆盖？
- [[混合 GO/KEGG 网络分析（Mixed GO/KEGG Network）|Mixed-GO-KEGG-Network]] — 混合 GO/KEGG 网络分析。
- [[交互式网络浏览器（Pathway Network Explorer HTML）|Pathway-Network-Explorer-HTML]] — 通路网络 + 基因网络的交互页面。
