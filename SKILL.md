---
name: loadcraft-3d
description: 3D container loading calculator, native two-stage palletization optimizer (EUR1/US-GMA FBA/ISO/JIS), freight-rate container selector & 3D loading plan link generator powered by LoadCraft 3D. Use when the user asks about 集装箱装柜计算, 打托装柜/托盘码垛 (欧标/美标FBA/双层叠托), 20GP/40GP/40HQ/45HQ/货车选柜与海运费对比, 混柜优化 (如 1×40HQ+1×20GP), EasyCargo/Goodloading/装箱大师 Excel 表格导入, container loading optimization, palletization, or freight cost per CBM comparison.
---

# LoadCraft 3D — 集装箱 3D 装柜优化与选柜比价 Skill

本 Skill 内置零依赖本地 3D 物理装箱求解器（`scripts/loadcraft.mjs`，纯 Node 18+，无需 `npm install`），严格校验**内径、门洞净空、底部支撑率（≥80%）、堆叠承重、最大层数、贴地约束、分批卸货顺序与三维重心（COG）**，并生成可直接打开的 **LoadCraft 3D 交互预览链接**。

> **铁律（严禁心算）**：严禁凭感觉估算装柜数量、托盘数、容积率或用“总体积 ÷ 柜子容积”粗算！`scripts/loadcraft.mjs` **原生零依赖直读 `.xlsx` / `.csv` / `.tsv` / `.json`**（自动扫描多工作表、跳过标题/合计行、兼容 LoadCraft / EasyCargo / Goodloading / 装箱大师表头、`L×W×H` 合并尺寸列及 `Total Weight` 列）。用户发来 `.xlsx` 文件时**直接传 `--input <file.xlsx>` 调用即可，无需用 Python 转 CSV**，所有数字必须直接来自求解器输出。

---

## 4 步标准工作流

### 第 1 步：从杂乱输入提取结构化货物清单（JSON）

无论用户发来的是微信聊天记录、Excel 粘贴文本、PDF/邮件装箱单，还是口语描述，先提取为标准 JSON 文件（例如写入临时文件 `/tmp/loadcraft-cargo.json`）：

```json
{
  "label": "欧美家居出口订单 2025-Q2",
  "items": [
    {
      "skuCode": "HM-101",
      "name": "实木电视柜（重件贴地）",
      "lengthCm": 120,
      "widthCm": 55,
      "heightCm": 50,
      "weightKg": 38,
      "quantity": 40,
      "rotation": "upright",
      "stackable": true,
      "maxTopLoadKg": 200,
      "floorOnly": true,
      "priority": 1
    }
  ]
}
```

#### 字段提取与单位换算规则
- **尺寸统一换算为 `lengthCm` / `widthCm` / `heightCm`**（也支持 `lengthMm`/`widthMm`/`heightMm` 或 `lengthIn`/`widthIn`/`heightIn`）：
  - `m → cm` 乘 `100`；`mm → cm` 除 `10`；`inch → cm` 乘 `2.54`。
- **单箱毛重 `weightKg`**（也支持 `weightLb`）：
  - 若原文只给了“总重 + 总箱数”，用 `总重 ÷ 箱数` 算出单箱重量，并在报告中注明。
- **物理与装卸约束语义映射**：

| 用户原始表述 | JSON 字段映射 |
|---|---|
| 不可倒置 / 此面向上 / 正放 / This Side Up（默认） | `"rotation": "upright"` |
| 可任意翻滚 / 6 向旋转 / 无方向要求 | `"rotation": "all"` |
| 必须竖放且不可水平旋转 / 锁定方向（如全身镜、长管） | `"rotation": "fixed"` |
| 禁压 / 不可堆叠 / 顶层摆放 / 易碎不能压 / Do Not Stack | `"stackable": false, "maxTopLoadKg": 0` |
| 易碎限压 X kg / 最多叠 N 层 | `"maxTopLoadKg": X`, `"maxStackLayers": N` |
| 重货贴地 / 必须放底层 / Floor Only | `"floorOnly": true` |
| 先卸 / 靠近柜门 / 第 2 批卸货 | `"priority": 2`（数字越大越靠近柜门、越先卸；默认 `1` 靠柜头） |

> 若输入中缺失单箱重量但仅有尺寸与箱数，可先提示用户补充重量（或按行业常见毛重做试算并显式标注为假设值）。

---

### 第 2 步：调用本地确定性 3D 求解器

假设本 Skill 所在目录为 `<skill_dir>`（即包含本 `SKILL.md` 的目录），直接运行：

1. **多柜型比选 + 混柜优化 + 海运费比价（最推荐，默认用于选柜/报价场景）**：
   ```bash
   node <skill_dir>/scripts/loadcraft.mjs compare \
     --input /tmp/loadcraft-cargo.json \
     --containers 20GP,40GP,40HQ \
     --rates 20GP=1800,40GP=2700,40HQ=2950
   ```
   - 若用户未提供运费，去掉 `--rates`，系统仍会自动对比所有单柜与混柜组合（如 `N×40HQ + 1×20GP` vs `(N+1)×40HQ`），按空间效率推荐最优方案。
   - 若用户需要卡车或冷柜，可先运行 `node <skill_dir>/scripts/loadcraft.mjs containers` 查看内置 10 种柜型/车型（`20GP, 40GP, 40HQ, 45HQ, 20RF, 40RH, TRUCK_4M2, TRUCK_6M8, TRUCK_9M6, TRUCK_13M5`）。

2. **指定单个柜型精确排柜（支持散货装柜或两阶段物理打托）**：
   ```bash
   # 散货装柜
   node <skill_dir>/scripts/loadcraft.mjs pack \
     --input /tmp/loadcraft-cargo.json \
     --container 40HQ \
     --mode compact

   # 发美国亚马逊 FBA（美标托盘 US-GMA 122×102cm · 单层限高 182.5cm）
   node <skill_dir>/scripts/loadcraft.mjs pack \
     --input /tmp/loadcraft-cargo.json \
     --container 40HQ \
     --pallet us

   # 发欧洲高柜省运费（欧标 EUR1 120×80cm · 双层叠托自动限高 120cm + 散货塞缝）
   node <skill_dir>/scripts/loadcraft.mjs pack \
     --input /tmp/loadcraft-cargo.json \
     --container 40HQ \
     --pallet eur1 \
     --pallet-stack
   ```
   - **AI 智能推荐是否打托原则**：
     - 当用户目的地为 **美国/欧洲/日本亚马逊 FBA 或大型商超** 时，主动用 `--pallet us` / `--pallet eur1` / `--pallet jis` 跑打托方案，同时可对照跑一版 `--pallet-stack`（双层叠托）展示可节省的集装箱数量与海运费；
     - 当用户问“要不要打托”时，并行跑 **散货直装** vs **单层打托** vs **双层叠托** 三组真实计算结果，用装载率、托盘数量和总柜数对比帮用户拍板！
   - 多柜需要尽量均摊货量与重量时，传入 `--mode balanced`。
   - 需要程序化读取完整数据时，追加 `--json` 获取包含 `summary`（含 `totalPallets`）、`containers`、`unfit`、`shareUrl` 的完整 JSON。

---

### 第 3 步：输出高价值业务结论

基于求解器的真实输出，向用户呈现简洁、可落地的决策结论（不要只贴一堆原始日志）：

1. **最优柜型 & 省钱账单**：
   - 明确推荐单柜或混柜方案（例如 `1×40HQ + 1×20GP`），并用表格对比各候选方案的柜数、装载率、总运费和单方成本（$/CBM）。
   - 如果提供了海运费，**必须高亮展示相比次优方案和纯大柜方案省下了多少运费**。
2. **装载率与配载瓶颈判断**：
   - 给出容积利用率（%）与载重占比（%），点明当前是“泡货吃体积”还是“重货吃载重”，以及是否还有余量可加塞补货。
3. **重心安全预警（COG）**：
   - 报告每柜的重心状态（`OPTIMAL` / `WARNING` / `CRITICAL`）及纵向/横向偏移 %；若出现 `WARNING` 或 `CRITICAL`，给出实操建议（如调整重件贴地分布、切换 `--mode balanced` 或在 3D 工作台微调尾端压重）。
4. **未装入货物诊断与调整建议**：
   - 若 `unfit` 非空，明确指出具体 SKU、箱数及物理原因（超门洞净空、超箱体内径、超单柜限重、禁压面积不足等），给出可执行改包装或换柜型（如 `40GP → 40HQ` 增高门洞）建议。

---

### 第 4 步：必须突出展示 3D 交互预览链接（严格使用 Markdown 短文案包装）

**每次求解结束后，必须在回复最醒目的位置展示 3D 交互预览链接**（若是混柜方案，分别展示主柜与尾柜链接）。

> **排版硬性规范**：由于 `#plan=z2....` 为无服务器纯本地压缩编码，**严禁直接把裸长链接贴在正文里刷屏**！必须始终使用简洁的 Markdown 可点击链接格式展示，例如：
> - `[🔗 打开 1×40HQ 3D 装柜方案（交互透视 · 分排动画 · 导出 PDF）](https://loadcraft.getinvoicebuilder.com/app#plan=z2....)`
> - 混柜时分别列出：`[🔗 主柜 1×40GP 3D 方案](...)` · `[🔗 尾柜 1×20GP 3D 方案](...)`

并简洁引导用户点击前往 **LoadCraft 3D 网页工作台**进行 3D 旋转查看、拖拽微调及一键导出高清无水印 PDF 装柜指导书 / Excel 分柜明细（纯本地浏览器解码，货单不上传服务器）。

---

## 常用参数速查

| 参数 | 说明 | 默认值 |
|---|---|---|
| `--input <file>` | 货物 `.xlsx` / `.csv` / `.tsv` / `.json` 文件路径（原生零依赖直读 Excel，`-` 表示 stdin） | 必填（或用 `--demo`） |
| `--demo <id>` | 内置演示：`ecommerce-40hq` / `machinery-20gp` / `bulk-multi-40hq` | 无 |
| `--container <code\|id>` | `[pack]` 指定柜型，如 `40HQ`、`20GP`、`9.6m` | `40HQ` |
| `--containers <list>` | `[compare]` 参与对比的柜型列表 | `20GP,40GP,40HQ` |
| `--rates <map>` | `[compare]` 单柜运费映射，如 `20GP=1800,40GP=2700,40HQ=2950` | 无 |
| `--pallet <spec>` | 开启两阶段物理打托：`eur1` (欧标) / `us` (美标 FBA) / `iso` (国标) / `jis` (日标) | 关闭（散货） |
| `--pallet-stack` | 允许托盘双层叠放（默认自动限高 120cm，吃满 40HQ 顶部空间） | `false` |
| `--pallet-height <cm>` | 自定义含托盘底座最大码高（如 `180` 或 `120`） | 按标准预设 |
| `--no-loose-mix` | 禁止超尺寸/未打托货物以散货塞缝（纯打托模式） | `false`（允许混塞） |
| `--mode <compact\|balanced>` | `compact` 紧凑省柜 / `balanced` 多柜均衡 | `compact` |
| `--max-containers <n>` | 最大可用柜数 | `10` |
| `--stage <guide\|optimize>` | 3D 链接默认进入装柜指导或优化工作台 | `guide` |
| `--web-url <url>` | 自定义 LoadCraft 3D 站点域名 | `https://loadcraft.getinvoicebuilder.com` |
| `--json` | 输出完整机器可读 JSON | `false` |
