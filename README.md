# Y染色体分型工具（Y-DNA Haplogroup）

**v1.7.59 · 2027-01-01** · 浏览器本地分型 · hg19 / hg38 / T2T 三套坐标 · ISOGG 小树 + Y-SNP（默认 YFull YTree）大树 · 古 DNA 模式 · RL 星簇/父系分层诊断

基因型矩阵（TXT/VCF/CSV）、chrY BAM、chrY FASTA 全部在浏览器本地处理，**不上传任何样本数据**。

## 快速开始

### 方式一：GitHub Pages（推荐，完全不依赖 Gitee）

1. 把本 ZIP 解压后的**所有文件（含隐藏的 `.github`、`.gitignore`、`.nojekyll`）**推到 GitHub 仓库根目录（分支 `main`）。
2. `Settings → Pages → Build and deployment` 选 `GitHub Actions`（仓库已带 `.github/workflows/pages.yml`），或选 `Deploy from a branch`（`main` / `/ (root)`）。
3. 打开 `https://<用户名>.github.io/<仓库名>/`。

资源加载顺序：**同目录 `resources/ytree_small.js`、`ytree_big.js` sidecar 优先**（同源 `<script>` 加载，不受跨域限制），找不到 sidecar 时才回退 Gitee 在线仓库。本包已附带完整 `resources/`，因此 Pages 页面不请求 Gitee 坐标与大树接口。

### 方式二：本地解压双击（无需联网）

解压后保持 `index.html` 与 `resources/` 同级，直接用 Chrome / Edge 打开 `index.html`（也可直接用 `Y染色体分型工具_瘦版_v1.7.59.html` 文件名）。`file://` 下 `<script src="./resources/...">` 不受 CORS 限制。也可运行 `python3 -m http.server 8000` 后访问本地端口。

单独使用不带 `resources/` 的瘦版 HTML 时，会自动回退 Gitee 在线 API 拉取坐标和 YFull 大树（需要网络可达 Gitee API）。

### 方式三：命令行

```bash
python3 -m pip install -r requirements.txt
python3 classifier.py sample.txt --assembly hg19 --json out.json --tsv out.tsv
python3 y_hg_bam.py sample_chrY.bam --assembly auto --json out.json --tsv out.tsv
```

## v1.7.59 主要能力

- **双参考并列**：ISOGG 小树（O1b1a1 等）与 Y-SNP 大树（YFull，含 `PK4*` 等末端命名）并列展示，PNG 导出同时带 ISOGG 与 Y-SNP 两列。
- **古 DNA 模式**：读段两端 trim、MAPQ/BQ/深度过滤；单纯低覆盖/质量差回退上游时 **Y-SNP 不自动标 `*`**；`PK4*` 仅对明确确认样本作为 Y-SNP 末端命名保留。
- **星簇 / 父系分层（强化学习策略）**：内置离线 Linear DQN 策略（52 维特征 × 9 动作，在补入主链间隙中间层的候选链上前进/回退/停步），区分六类形态：`已细分支系（RESOLVED）`、`星簇辐射候选（STAR）`、`父系分层·上一层与本层间（STRAT_ABOVE）`、`父系分层·本层与下游支系间（STRAT_BELOW）`、`低覆盖保守上游（LOWCOV）`、`混合/污染冲突（MIXED）`。
  - 分层切层位置细分：区分「上一层 P 与本层 N 之间新切一层 X」（本层未站稳，样本确证在中间层 X）与「本层 N 与下游支系 K 之间新切一层 Y」（本层已强阳站稳、Y 另有强阳而下游 K 未稳定主导分化），RL 停步候选节点即新切层本身。
  - 父系分层按 Y 谱系层级分叉与共祖深度口径理解，不再与混合/污染混为一谈；原 `layerScore` 归位为「Y 混合 / 污染冲突提示」。
  - 模型在真实 YFull v14.06.0 拓扑上构造模拟环境离线训练（36 轮，Adam + 经验回放 + 目标网络 + Huber 损失），训练与浏览器推理共用同一份 `rl_paternal_core.js` 特征与展开链代码。
  - 独立模拟留出集（种子 987654321，2520 例含 OOD）：总准确率 94.05%、宏 F1 93.99%；STRAT_ABOVE 召回 93.10%（精确停对新切层节点 92.14%），STRAT_BELOW 召回 95.00%（精确停对新切层节点 89.05%），两方向互混率 0.71% / 0.95%，低覆盖误判星率 0.00%。现代切层子集精确停层 94.62% / 90.38%，低覆盖误判分层率 0.00%。以上为模拟机制测试指标，单样本 Y 形态不等同于群体扩张/TMRCA 证明。

## 从源码重建与重训

```bash
# 重新生成瘦版 HTML（读取 data/*.json.gz 与 template.html，输出到 final/）
python3 build_html.py --lean

# 重新生成 resources/ 侧车脚本（也可重设 INDEX 名称后复制到 index.html）
python3 make_sidecars.py

# 重新训练 RL 策略（需本机有 node 与 python3/numpy；输出 rl_paternal_model.json）
python3 train_paternal_rl.py
```

## 目录说明

- `index.html`：瘦版主程序（约 0.4 MB，坐标/大树外置，内联前端 BAM 解析 bundle）。
- `template.html` / `build_html.py`：页面模板与瘦版构建脚本。
- `resources/ytree_small.js`：三套坐标 SNP 表 + ISOGG 树（gzip+base64）。
- `resources/ytree_big.js`：YFull 大树（gzip+base64）。
- `assets/bam.bundle.js`：前端 BAM 解析依赖（构建时已内联进 HTML）。
- `rl_paternal_core.js` / `train_paternal_rl.py` / `rl_paternal_model.json`：RL 共享内核、训练脚本与权重参数。
- `core.py` / `classifier.py` / `y_hg_bam.py` / `y_hg_bigtree.py`：命令行分型与 BAM pileup 内核。
- `data/`：压缩参考数据与坐标转换段来源。

## 说明

- 本工具仅用于遗传与祖源研究，不构成医学或临床结论。
- 页面与仓库文件不注入任何第三方平台水印或统计脚本。

index.html MD5：`26a588d47295dcb5c2f71482317e5598`
