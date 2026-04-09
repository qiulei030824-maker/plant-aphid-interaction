# 蚜虫效应蛋白-黄瓜互作机制研究：基于病原菌效应蛋白知识迁移与跨物种单细胞图谱

**工作目录**: `/data5/qiulei/onepiece`

## 研究框架
- **核心创新**：利用病原菌效应蛋白-植物互作网络（InTxDB、PHI-base）作为知识锚点，结合植物单细胞图谱（拟南芥GSE226826、马铃薯SSTA-PPI），通过跨物种同源映射和通路富集分析，预测蚜虫效应蛋白在黄瓜中的潜在靶标蛋白。
- **三大科学问题**：
  - Q1：哪些黄瓜蛋白是蚜虫效应蛋白的潜在靶标？（靶标预测）
  - Q2：这些靶标蛋白在细胞类型层面如何分布？与已知病原菌效应蛋白靶标有何细胞类型保守性？（细胞图谱定位）
  - Q3：跨刺吸式昆虫比较中，哪些靶标蛋白/通路是保守靶向的？（保守性分析）

## 执行规则（Cline 必须遵守）
1. **进度标记**：每完成一个任务，立即将 `[ ]` 改为 `[x]` 并保存 `todo.md`。
2. **心跳机制**：任何任务执行超过 10 分钟未输出结果时，自动打印“仍在执行 [任务编号] ...”，避免超时断开。
3. **用户交互**：遇到需要手动输入（如密码、确认大文件下载）时，立即暂停并询问用户。
4. **自动重试**：任务失败时，自动读取错误信息，修正代码/命令并重试，最多 3 次。重试间隔 5 秒。
5. **错误分析**：3 次重试仍失败，调用 `sequential-thinking` MCP 分析原因，将分析报告写入 `logs/error_analysis_{task_id}_{timestamp}.md`，然后标记任务为 `[failed]` 并继续下一个任务。
6. **跳过机制**：用户可随时说“跳过当前任务”，Cline 标记 `[skipped]` 并继续。
7. **状态恢复**：每次启动时，读取 `todo.md` 和 `memory-bank/`，从中断点继续执行。

## MCP & Skills 使用策略
- **sequential-thinking**: 在参数选择、权重分配、错误诊断等复杂决策时调用。
- **knowledge-graph-memory**: 所有效应蛋白、靶标、细胞类型、通路关系存入知识图谱，支持查询和推理。
- **github-docker**: 版本控制、环境容器化、自动部署。
- **其他 Skills**: `find-skills`, `bioSkills`, `claude-scientific-skills`, `ontology`, `self-improving`, `humanizer`, `skill-vetter` 等按需调用。

---

## 阶段 0：环境初始化与技能/MCP准备
- [x] 0.1 在 `/data5/qiulei/onepiece` 下创建项目目录结构（data/, notebooks/, scripts/, results/, envs/, effector_pred/, cross_species/, kg/, logs/）。
- [failed] 0.2 创建 conda 环境 `aphid_cuke`，安装依赖：scanpy, pandas, numpy, matplotlib, seaborn, jupyter, orthofinder, diamond, blast+, r-base, r-seurat, scikit-learn, bioservices。导出环境到 `envs/environment.yaml`。
- [ ] 0.3 初始化 git 仓库，添加 `.gitignore`。使用 `github-docker` MCP 创建远程仓库（如 `plant-aphid-interaction`），配置自动推送。
- [ ] 0.4 使用 `github-docker` MCP 构建 Docker 镜像（`envs/Dockerfile`），基于 `continuumio/miniconda3`，复制环境文件并安装依赖。
- [ ] 0.5 在 Cline 中开启 Memory Bank，初始化 `memory-bank/` 文件夹。
- [ ] 0.6 调用 `find-skills` 列出所有可用技能，输出到 `results/skills_inventory.md`。调用 `skill-vetter` 验证核心技能。
- [ ] 0.7 初始化 `knowledge-graph-memory` MCP：创建知识图谱数据库（推荐 Neo4j 或本地图数据库），定义实体类型（Effector, Target, CellType, Pathway, Species, Evidence）和关系（TARGETS, LOCALIZED_IN, PARTICIPATES_IN, HAS_EVIDENCE, PREDICTED_TARGET, CONSERVED_ACROSS）。配置保存到 `kg/kg_config.json`。
- [ ] 0.8 调用 `sequential-thinking` MCP 进行“课题风险与缓解策略”链式思考，输出结构化推理日志，保存到 `logs/risk_mitigation_plan.md`。

## 阶段 1：核心数据收集与预处理
### 1.1 病原菌效应蛋白-植物靶标数据（知识锚点）
- [ ] 1.1.1 调用 `bioSkills` 的 `fetch_intxdb` 从 InTxDB (https://bis.zju.edu.cn/InTxDB/) 下载数据，保存为 `data/ppi/intxdb_plant.csv`。
- [ ] 1.1.2 调用 `bioSkills` 的 `fetch_phibase` 从 PHI-base v5.1 下载数据，保存为 `data/ppi/phibase_plant.csv`。
- [ ] 1.1.3 整合两个来源，构建标准化知识库 `data/ppi/effector_target_knowledge.csv`。
- [ ] 1.1.4 使用 `ontology` 技能标准化靶标基因的 GO 术语，输出 `data/ppi/target_go_standardized.csv`。
- [ ] 1.1.5 将知识库导入 `knowledge-graph-memory`：为每个 (effector, target, evidence) 创建节点和关系，并关联 GO 注释。
- [ ] 1.1.6 提取知识库中靶标蛋白的拟南芥同源基因（使用 OrthoFinder 或 Ensembl），构建“效应蛋白→植物靶标同源家族”映射表，输出 `data/ppi/target_orthogroups.csv`。

### 1.2 植物单细胞转录组数据（细胞类型图谱）
- [ ] 1.2.1 调用 `bioSkills` 的 `fetch_geo` 下载拟南芥 GSE226826（Pst DC3000 9h 和 Mock），输出 `data/raw/GSE226826/`。
- [ ] 1.2.2 使用 scanpy 处理拟南芥数据：质控→标准化→PCA→UMAP→Leiden 聚类→细胞类型注释。调用 `claude-scientific-skills` 的 `scanpy_pipeline` 模块，保存为 `data/processed/ath_pst.h5ad`。
- [ ] 1.2.3 （可选）下载马铃薯 SSTA-PPI 空间转录组数据（CNGBdb CNP0007678），获取表达矩阵和空间坐标，保存为 `data/processed/stu_infestans.h5ad`。
- [ ] 1.2.4 提取细胞类型标记基因，保存到 `results/tables/celltype_markers_{species}.csv`。将细胞类型信息导入知识图谱。

### 1.3 黄瓜基因组与蛋白注释
- [ ] 1.3.1 从 Cucurbit Genomics Database (http://cucurbitgenomics.org/) 下载黄瓜 CsaV3 版本基因组和蛋白注释，保存到 `data/external/cucumber/`。
- [ ] 1.3.2 构建黄瓜蛋白 BLAST 数据库：`makeblastdb -in cucumber_pep.fasta -dbtype prot -out data/external/cucumber/cucumber_blastdb`。
- [ ] 1.3.3 使用 `ontology` 技能对黄瓜全蛋白组进行 GO/KEGG 注释（调用 eggNOG-mapper 或 InterProScan），保存为 `data/external/cucumber_functional_anno.tsv`。
- [ ] 1.3.4 将黄瓜蛋白节点导入知识图谱，关联其功能注释。

### 1.4 蚜虫效应蛋白数据（你的预测结果）
- [ ] 1.4.1 将棉蚜及其他刺吸式昆虫的效应蛋白预测结果整理为统一格式，放入 `data/effectors/`，CSV 列：`species | effector_id | protein_sequence | predicted_features`。
- [ ] 1.4.2 构建各昆虫效应蛋白的 BLAST 数据库。
- [ ] 1.4.3 将效应蛋白节点导入知识图谱，标记所属物种和预测特征。

## 阶段 2：知识迁移与靶标预测（核心创新）
### 2.1 效应蛋白序列相似性搜索
- [ ] 2.1.1 调用 `bioSkills` 的 `blastp`，将蚜虫效应蛋白与病原菌效应蛋白比对。调用 `sequential-thinking` 确定最优 e-value 阈值，输出比对结果 `results/effector_homology_raw.tsv`。
- [ ] 2.1.2 对于每个匹配的同源效应蛋白，检索其已知靶标，通过 BLASTP 映射到黄瓜同源蛋白，生成第一类候选靶标 `results/targets_by_effector_homology.csv`。
- [ ] 2.1.3 将同源关系导入知识图谱：创建 `EFFECT_HOMOLOGY` 关系。

### 2.2 靶标蛋白功能富集与通路汇聚分析
- [ ] 2.2.1 使用 `claude-scientific-skills` 的 `enrichment_analysis` 模块，识别被多种效应蛋白频繁靶向的“热点通路”，保存 `results/hotspot_pathways.csv`。
- [ ] 2.2.2 筛选黄瓜中参与“热点通路”的蛋白，作为第二类候选靶标 `results/targets_by_pathway_convergence.csv`。
- [ ] 2.2.3 在知识图谱中创建 `PARTICIPATES_IN` 关系。

### 2.3 基于共表达的靶标推断（可选）
- [ ] 2.3.1 如果有黄瓜时间序列转录组数据，调用 `claude-scientific-skills` 的 `coexpression` 模块，输出 `results/targets_by_coexpression.csv`。

### 2.4 多证据整合打分与筛选
- [ ] 2.4.1 调用 `sequential-thinking` 确定多证据权重（同源性、通路、细胞类型）。使用 `claude-scientific-skills` 的 `weighted_scoring` 计算综合得分，输出 `results/tables/effector_target_predictions_ranked.csv`。
- [ ] 2.4.2 调用 `humanizer` 生成 Top 20 候选报告 `results/top20_candidates_report.md`。
- [ ] 2.4.3 将最终候选靶标及其得分导入知识图谱，创建 `PREDICTED_TARGET` 关系。

## 阶段 3：细胞类型图谱定位（Q2）
### 3.1 靶标基因在拟南芥单细胞图谱中的表达定位
- [ ] 3.1.1 将黄瓜候选靶标映射到拟南芥同源基因，保存 `data/external/cucumber_ath_orthologs.csv`。
- [ ] 3.1.2 调用 `claude-scientific-skills` 的 `celltype_specificity` 计算表达特异性指数，输出 `results/tables/target_celltype_scores.csv`。使用 `ontology` 标准化细胞类型术语。
- [ ] 3.1.3 绘制点图 `results/figures/target_celltype_dotplot.pdf`。
- [ ] 3.1.4 将细胞类型定位信息导入知识图谱：创建 `LOCALIZED_IN` 关系。

### 3.2 细胞类型保守性分析
- [ ] 3.2.1 利用 Xue et al., Cell 2025 的“细胞类型奠基基因”列表，验证靶标同源基因的细胞类型注释保守性，输出 `results/tables/celltype_conservation_scores.csv`。
- [ ] 3.2.2 绘制“效应蛋白-靶标-细胞类型”网络图 `results/figures/effector_target_celltype_network.pdf`。
- [ ] 3.2.3 使用 `skill-vetter` 验证细胞类型映射准确性，输出 `results/celltype_mapping_validation.txt`。
- [ ] 3.2.4 调用 `knowledge-graph-memory` 查询：“列出所有被棉蚜效应蛋白靶向且在拟南芥叶肉细胞中高表达的黄瓜蛋白”，保存到 `results/kg_queries.md`。

## 阶段 4：跨刺吸式昆虫保守性分析（Q3）
### 4.1 多昆虫效应蛋白靶标比较
- [ ] 4.1.1 调用 `self-improving-agent-cn` 自动对棉蚜、桃蚜、稻飞虱运行靶标预测流程，输出各昆虫的候选靶标列表到 `results/tables/`。
- [ ] 4.1.2 绘制韦恩图 `results/figures/conserved_targets_venn.pdf`。
- [ ] 4.1.3 对保守靶标进行 GO/KEGG 富集分析，输出 `results/tables/conserved_target_enrichment.csv`。
- [ ] 4.1.4 将跨昆虫保守性导入知识图谱：创建 `CONSERVED_ACROSS` 关系。

### 4.2 与病原菌效应蛋白靶标的比较
- [ ] 4.2.1 比较蚜虫候选靶标与已知病原菌效应蛋白靶标的重叠，输出 `results/tables/cross_kingdom_overlap.csv`。
- [ ] 4.2.2 识别共同靶向的黄瓜蛋白/通路，输出 `results/tables/cross_kingdom_conserved_targets.csv`。
- [ ] 4.2.3 调用 `sequential-thinking` 分析跨界保守靶标的生物学意义，保存到 `logs/cross_kingdom_interpretation.md`。

## 阶段 5：实验验证建议与论文图表准备
### 5.1 验证优先级排序
- [ ] 5.1.1 调用 `sequential-thinking` 进行“候选靶标验证优先级排序”，输出推荐 Top 5-10 对及理由。
- [ ] 5.1.2 调用 `humanizer` 生成验证建议报告 `results/validation_recommendations.md`。
- [ ] 5.1.3 使用 `github-docker` MCP 将验证建议提交为 GitHub Issue（或保存为 `docs/validation_plan.md`）。

### 5.2 核心图表生成
- [ ] 5.2.1 研究框架流程图（手动绘制或调用工具）。
- [ ] 5.2.2 拟南芥单细胞图谱 UMAP 图。
- [ ] 5.2.3 靶标基因细胞类型表达点图/热图。
- [ ] 5.2.4 多昆虫保守靶标韦恩图。
- [ ] 5.2.5 效应蛋白-靶标-细胞类型网络图。
- [ ] 5.2.6 候选靶标排序表（Excel/CSV）。
- [ ] 每张图调用 `humanizer` 撰写图注，保存到 `results/figures/legends/`。

### 5.3 可复现性整理
- [ ] 5.3.1 将所有分析步骤整理为 Jupyter Notebook `notebooks/master_analysis.ipynb`，使用 `skill-vetter` 验证可执行性。
- [ ] 5.3.2 使用 `github-docker` MCP 将整个项目推送到 GitHub，并构建 Docker 镜像推送到容器仓库。
- [ ] 5.3.3 更新 `memory-bank/progress.md`。
- [ ] 5.3.4 打包补充材料 `results/supplementary_materials.zip`。
- [ ] 5.3.5 调用 `humanizer` 生成方法部分初稿 `results/manuscript_methods_draft.md`。
- [ ] 5.3.6 将知识图谱导出为 GraphML 或 CSV，保存到 `kg/kg_export/`。

## 阶段 6：长期维护与扩展
- [ ] 6.1 设置 GitHub Actions（通过 `github-docker` MCP 配置），每月自动检查 InTxDB/PHI-base 更新，触发重新分析并生成差异报告。
- [ ] 6.2 当新的黄瓜单细胞数据发表后，更新图谱和靶标定位。
- [ ] 6.3 将完整流程封装为 Cline Skill `effector_target_predictor`，并注册到 `self-improving`。
- [ ] 6.4 若有湿实验结果，更新知识图谱中的验证状态（添加 `VALIDATED` 关系），并生成最终版图表。
- [ ] 6.5 使用 `knowledge-graph-memory` 的查询功能生成统计报告，保存到 `results/kg_statistics.md`。