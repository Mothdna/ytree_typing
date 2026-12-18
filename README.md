# Y染色体分型工具（Y-DNA Haplogroup）

**v1.7.35 · 2026-12-16** · 本地分型 · 三套坐标 · ISOGG 小树 + YFull YTree 大树 + 外部树

一个不依赖服务器的 Y 单倍群分型工具：芯片矩阵 TXT / VCF / CSV、chrY BAM 都可以直接在浏览器里跑，基因型与 BAM **不上传**。网页端支持 hg19 / hg38 / T2T-CHM13v2.0 三套坐标，结果区给出 ISOGG 与 Y-SNP 双参考分型、Y 树链路（逐层阳性/阴性/缺失/覆盖/可信度），并可导出 PNG 结果卡。

![页面](docs/screenshot-page.png)

![Y 树](docs/screenshot-y-tree.png)

## 快速开始

### 方式一：GitHub Pages（推荐）

1. 把本仓库推到 GitHub。
2. `Settings → Pages → Build and deployment`，Source 选 `GitHub Actions`（仓库已带 `pages.yml`，push 后自动发布）；也可选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 打开 `https://<用户名>.github.io/<仓库名>/`。

`index.html` 在根目录，`resources/ytree_small.js`、`resources/ytree_big.js` 是离线资源兜底；页面优先从 Gitee 拉取更新资源，失败时自动落到同目录 sidecar。

### 方式二：本地打开

直接双击 `index.html` 即可（`file://` 下 script 侧车不受跨域限制）。也可以：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

### 方式三：命令行

```bash
python3 -m pip install -r requirements.txt

# 芯片 / 矩阵 TXT
python3 classifier.py sample.txt --assembly hg19 --json out.json --tsv out.tsv

# chrY BAM（无需 .bai，自动识别坐标版本）
python3 y_hg_bam.py sample_chrY.bam --assembly auto --json out.json --tsv out.tsv
```

矩阵列：`#rsid  chromosome  position  genotype`，染色体列支持 `Y / 24 / chrY`；`--assembly` 可选 `hg19 / hg38 / t2t`。

## 功能

- **三套坐标**：GRCh37/hg19、GRCh38/hg38、T2T-CHM13v2.0；BAM 按 chrY 长度自动判版本，也可手动切换。
- **双参考结果**：ISOGG 小树（主干层级）+ Y-SNP 大树（默认 YFull YTree v14.06.0；可换外部树）。
- **外部 Y 树窗口**：默认收起、带展开过渡动画；支持 YFull / FTDNA / 23魔方 `nodes` 格式的 `.json` / `.json.gz` / `.zip`。载入外部树后本次分析**跳过默认大树下载**；移除后恢复默认。23魔方树会自动剔除跨节点重复位点。
- **Y 树链路**：结果卡直接给出链路层数与高/中/低/未覆盖统计；分析细节内以缩进 Y 树展示全链路，每个节点挂出阳性/阴性/杂合 SNP，右侧标注该层阳性、阴性、缺失、覆盖与可信度。
- **逐层可信度表**：每一层的阳性 / 阴性 / 缺失 / 覆盖 / 可信度 / 判定依据完整列出，最佳层级高亮。
- **PNG 结果卡**：导出图内每一层带可信度徽标，并附全链路分层统计。
- **纯本地**：没有上传接口；BAM 在浏览器内顺序流式 pileup，不需要索引。

## 分型口径

- 候选支系：自身有衍生位点（或 2 个杂合）的节点。
- 路径得分：`匹配 +0.5×杂合 −1.5×不匹配 −2.5×冲突`；未覆盖不扣分。
- 默认自动 15% 容忍；自动档沿主链下探到有衍生命中且无强反证的最深子节点。
- 低覆盖末梢（参考覆盖 <2%、阳性 <2）标注候选，不硬报单倍群。
- BAM：MAPQ ≥20、碱基质量 ≥20、深度 ≥3 才 call；次等位频率 ≥20% 且深度 ≥4 记为杂合/异质，单列不计入纯合打分；duplicate / secondary / supplementary / unmapped / indel / N / 软夹跳过。
- 逐层可信度：`der>0 且 anc>0 → 冲突`；`der=0 且有阴性 → 阴性`；`der≥3 且覆盖≥20% → 高`；`der=2 → 中`；`der=1 → 低`；覆盖 <20% 的高降到中并注明“覆盖偏低”；无有效 call → 未覆盖。
- 仅供祖源研究参考，不构成医学或临床结论。

## 实测

样本 `ERR1173299`（GRCh38 chrY BAM，研究项目 ERP010096）：

| 参考 | 结果 | 覆盖 | 路径匹配/不匹配/冲突 |
| --- | --- | --- | --- |
| ISOGG 小树 | **O2a2b1** | 3.1% | 37 / 0 / 0 |
| FTDNA 大树 | **O-CTS10535** | 3.3% | 31 / 4 / 0 |
| 23魔方外部树 | **O-MF89760** | 3.0% | 36 / 3 / 0 |

ISOGG 21 层、FTDNA 31 层、23魔方 48 层均可在 Y 树中完整展开。

## 目录

```
index.html                 预构建网页（v1.7.35）
resources/
  ytree_small.js           三套坐标 + ISOGG 骨干树（离线兜底，gzip+base64）
  ytree_big.js             默认大树离线兜底（YFull YTree；缺失时回退旧 FTDNA 大包）
data/
  ref_snps.hg19.json.gz    ISOGG 2021-11-08 策展版，hg19 89,465 位点
  ref_snps.hg38.json.gz    hg38 89,465 位点
  ref_snps.t2t.json.gz     T2T 88,657 位点
  ref_tree.json.gz         骨干层级树
  tree_ftdna.json.gz       旧 FTDNA 兜底大树，111,743 节点 / 812,987 位点
core.py                    共享分型内核
classifier.py              TXT / 矩阵 CLI
y_hg_bam.py                BAM CLI（pysam pileup）
y_hg_bigtree.py            大树 CLI
cache_pileup.py            一次性扫描 BAM，缓存位点供多树复用
build_html.py              由模板 + 数据生成瘦版 HTML
build_ref_2021.py          生成 ISOGG 参考集
build_trees.py             标准化 FTDNA / 外部大树
template.html              网页模板（前端分型 + Y 树 + PNG）
assets/bam.bundle.js       前端 BAM 解析 bundle
make_sidecars.py           生成 resources/*.js 离线侧车
```

## 重新构建

```bash
python3 build_html.py --lean
# 输出 final/Y染色体单倍群分型工具_瘦版_v1.7.10.html
cp "final/Y染色体单倍群分型工具_瘦版_v1.7.10.html" index.html

python3 make_sidecars.py
```

数据文件读取优先 `.json`，缺失时自动回退 `.json.gz`，所以仓库只保留压缩包也能跑 CLI 与构建。

## 数据来源与边界

- ISOGG 小树：ISOGG 2021-11-08 策展版 SNP 表（pathPhynder 快照），hg19/hg38 双坐标 89,465 位点，T2T 派生 88,657。
- 默认大树：YFull YTree v14.06.0，hg38 坐标映射，69,676 节点 / 355,142 双等位位点（YBrowse / FTDNA / 23魔方坐标映射）；加载失败时回退旧 FTDNA Y-DNA Haplotree 快照（111,743 节点 / 812,987 位点）。
- **不内置 23魔方树**（该树存在法律争议）；需要时用「外部 Y 树」窗口自行载入，工具会自动去重跨节点同名同位点。
- 大树为 hg38 坐标；hg19 / T2T 样本以 ISOGG 小树三套坐标为准。
- 第三方数据、树形结构与商标归各来源所有；本仓库代码采用 MIT，数据不随代码授权。使用者需自行确认数据来源的使用条款。

## 许可

代码：MIT（见 `LICENSE`）。数据与参考树：版权归原来源，仓库仅作研究复现与格式转换，不构成再授权。禁止用于医疗诊断或临床决策。

## 变更记录（近期）

- **v1.7.35**：点击「清空」时结果数值以过渡动效退场：两张结果卡的置信徽标、主分型名、树名、指标值与链路徽标按 DOM 顺序错峰（14ms）淡出并轻微上移/收缩（200ms，emphasized 加速退出），全部落位后再切回占位，占位数值以同节奏轻抬淡入；退场约 0.4s，减少动态偏好下直接复位；退场期间开始新分型会自动取消旧动画并复位。
- **v1.7.34**：默认大树资源链路从旧 FTDNA Gitee 仓库切换到 `mothdna/ytree-of-yfull` 的 YFull YTree v14.06.0（hg38 坐标映射，69,676 节点 / 355,142 双等位位点）；加载器自动识别 YFull/FTDNA 坐标版标准结构包，原始 YFull 快照（无坐标）不再用于分型。新源取不到标准大树时自动回退旧 FTDNA 大包，保障线上第二参考可用。外部树入口放宽到 `.zip` 资源包；界面与结果卡文案改为中性「默认大树 / YFull YTree」，实际树名以包内 `meta.label` 为准。
- **v1.7.24**：增强文件类型与位点格式自动识别。按内容识别 VCF、23andMe、AncestryDNA、等位分列 CSV、带表头矩阵和 3–5 列无表头矩阵；兼容制表/逗号/分号/空白分隔、带引号 CSV、allele1/allele2 分列、VCF 多等位与单倍体 GT、chrY/24/CP086569.2 等染色体写法。坐标判定新增 VCF `##contig`/`##reference` 与文件头声明识别；矩阵样本按三套参考的位点重合自动判定（带置信门槛，避免低证据误切）。支持直接读取 .txt.gz / .vcf.gz 文本压缩包。载入卡与结果栏会标注识别出的格式和坐标来源。
- **v1.7.23**：删掉页面顶部「坐标资源未内嵌…」整段说明；启动后直接进入双栏工作区。
- **v1.7.22**：左栏「外部 Y 树」与「输入样本」上下对调（外部树在上、样本载入在下）；输入卡自动撑满剩余高度，底边仍与右侧结果栏对齐。
- **v1.7.21**：外部 Y 树载入区从右栏移到左栏，紧贴输入卡下方并固定贴底；输入卡不再撑满整列，左栏总高与右侧结果栏一致，外置树底部与结果栏底部对齐。版本徽标移到页头右上角，与标题同一行。
- **v1.7.20**：桌面端改为紧凑双栏：左侧输入卡；右侧外部 Y 树 + 分析结果（两栏等宽等高）；下一行左 ISOGG 细节、右 Y-SNP 细节（等宽等高，展开时同步撑高）；再下方导出条与「口径与限制」整行铺满。结果区改为静态占位卡与静态细节面板，分析完成后就地填充，清空即复位；窄屏（<1100px）自动回落单列。
- **v1.7.17**：按「添加框悬停动效」接入 M3 过渡（cubic-bezier(.2,0,0,1)、150/300/450ms）；按钮与投放框悬停/点击放大 2–3% 并抬起边缘投影，点击涟漪 600ms，投影随退场同步回落。
- **v1.7.16**：右上角版本徽标只显示版本号，不再带构建日期。
- **v1.7.15**：结果区改为首屏预加载骨架（双结果卡、细节面板、导出条），分析完成后就地填充，清空后复位。
- **v1.7.14**：回退 v1.7.11–v1.7.13 的全部视觉改动（按压光影、按钮重塑），视觉基线回到 v1.7.10，仅保留更名与页头文案删减。
- **v1.7.13**：主按钮定为浓艳深靛蓝 #1E2A78（旧版平面造型），去掉重复的渐变规则。
- **v1.7.12**：主按钮恢复旧版平面造型，底色改为浓艳深宝蓝 #0A4A9A，按下加深并内陷。
- **v1.7.11**：工具更名为「Y染色体分型工具」，去掉页头的口径徽标与隐私说明长文；全部可点控件统一为实体按压手感（分层浮起投影、按下内陷、指尖光晕、松手回弹）。
- **v1.7.10**：修正 T2T-CHM13v2.0 的 chrY 识别（参考名 `CP086569.2`，按长度 62,460,029 bp 匹配），补内嵌 hg38↔T2T 段偏移表（24.4 Mb / 4,610 段），T2T BAM 可直接出 ISOGG + Y-SNP 双结果。
- **v1.7.9**：树形链路改为 Y 树视图，按层级缩进展示全链路，节点挂出 SNP 与逐层阳性/阴性/缺失/覆盖/可信度；结果卡增加链路层数与置信分布摘要；PNG 增加全链路分层统计。
- **v1.7.8**：在 1.7.6 基线上加入逐层可信度表与节点可信度徽标；修复命中 SNP 表列宽与对齐。
- **v1.7.6**：BAM 直读加入 read 区间预过滤与 CIGAR 匹配块二分定位。
- **v1.7.4**：修复 BAM 直读“先定扫描目标、后等大树载入”的时序 Bug。
- **v1.7.3**：新增默认收起、带过渡动画的外部 Y 树窗口；载入外部树后跳过 FTDNA 下载。
- **v1.7.2**：23魔方树按同名同位点去重，避免共享位点抬高无关支系。
