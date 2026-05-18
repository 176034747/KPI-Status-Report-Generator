# KPI 月度达成分析 Skill

## 概述

本 Skill 用于自动化分析数字化转型中心各部门月度 KPI 达成情况，从飞书文档读取原始数据，经人工审核判断后生成专业 HTML 报告并导出 PNG 长图，适用于邮件公告和会议展示。

## 适用范围

- **组织**：数字化转型中心下属各部门
- **周期**：月度（每月初分析上月数据）
- **数据源**：飞书文档「我的文件夹/KPI管理/部门级KPI」文件夹下的 xlsx 文件
- **输出**：HTML 报告 + PNG 长图

## 依赖要求

```bash
# Python 依赖
pip install pandas openpyxl playwright
python -m playwright install chromium

# 飞书 CLI（全局安装）
npm install -g @larksuite/cli

# 首次使用需登录授权
lark-cli auth login
```

## 完整执行流程

```
Step 1: 从飞书下载各部门 xlsx 文件
    ↓
Step 2: 用 pandas 逐行解析各部门 KPI 数据（含列位置映射）
    ↓
Step 3: 人工审核每个 KPI 的达成判断（manual_judgments）
    ↓
Step 4: 生成 kpi_data_judged.json（统一数据格式）
    ↓
Step 5: 用 gen_report_final_v2.py 生成 HTML 报告
    ↓
Step 6: 用 html_to_png_pw3.py 导出 PNG 长图
```

---

## Step 1: 数据下载

### 飞书文件夹信息

- **路径**：我的文件夹/KPI管理/部门级KPI
- **文件夹 Token**：`RrEUfTu8UlQUhudwdrUcjkVanLc`

### 各部门文件 Token

| 部门 | 文件名 | Token |
|------|--------|-------|
| 运营数字化 | 运营数字化.xlsx | Tqd6b706joRtkHxdz9ncvoJgnWh |
| IT服务 | IT服务.xlsx | HkNKbXlnRouWGTxGXt6cs5TBnAd |
| 基础架构 | 基础架构.xlsx | AJzEbs6uZoVkJVxQ4Dqcz6NTn8b |
| 数字化企划部 | 数字化企划部.xlsx | VlEsbZVU9oROkGx0i6Lc6wzgnDg |
| 平台数字化 | 平台数字化.xlsx | DwIDbZkRwoWGfYxyRjmcSkhMnib |
| 产品数字化 | 产品数字化.xlsx | H7LObgTCnoPEfmxzUCccBf2AnRg |
| 信息安全管理部 | 信息安全管理部.xlsx | IgsBbMG6vo7F0Cxizvoc7zqQn2e |

### 下载命令

```bash
# 方式1：使用 lark-cli 下载
lark-cli drive +download <file_token> --output <本地路径>

# 方式2：使用 lark-cli drive files list 获取文件列表
lark-cli drive files list --folder <folder_token>
```

> **注意**：文件格式为 xlsx（非飞书原生电子表格），需用 pandas 读取，不能用 lark-cli sheets 命令。

---

## Step 2: 数据读取与解析

### 关键原则

1. **所有文件使用 `header=None` 读取**，不依赖表头自动识别
2. **Row 0 为表头行，Row 1 为月份行，数据从 Row 2 开始**
3. **通过序号列（seq_col）识别有效数据行**：序号必须可转为整数
4. **月度目标和实际达成采用"双行结构"**：目标行下一行（序号列为空/含"实际"）为实际达成行
5. **列位置因部门而异**，必须按部门单独配置

### 各部门列位置映射表

| 部门 | Sheet名称 | 起始行 | seq_col | name_col | annual_col | month_col | 特殊说明 |
|------|-----------|--------|---------|----------|------------|-----------|----------|
| 运营数字化 | Y26部门KPI | 2 | 0 | 1 | 5 | 14 | 标准结构 |
| IT服务 | Sheet1 | 2 | 0 | 1 | 5 | 12 | 标准结构 |
| 基础架构 | Sheet1 | 2 | 0 | 1 | 5 | 12 | 标准结构 |
| 数字化企划部-IPD推进组 | IPD组KPI | 2 | **1** | **3** | **7** | 14 | 序号在Col 1 |
| 数字化企划部-流程组 | 流程组KPI | 2 | **1** | **3** | **7** | **15** | 序号在Col 1，月份在Col 15 |
| 数字化企划部-数据组 | 数据组KPI | 2 | 0 | 1 | 5 | 12 | 标准结构 |
| 平台数字化 | 平台数字化KPI 26年 | **1** | 0 | 1 | 5 | **13** | 从Row 1开始 |
| 产品数字化 | **9255关键任务** | **1** | 0 | 1 | 5 | 12 | **非默认Sheet** |
| 信息安全管理部 | Sheet1 | 2 | 0 | 1 | 5 | 12 | 标准结构 |

> **⚠️ 关键陷阱**：
> - 数字化企划部的 IPD推进组和流程组，序号在 **Col 1**（非 Col 0），KPI名称在 **Col 3**（非 Col 1）
> - 流程组的月份列在 **Col 15**（非 Col 14）
> - 产品数字化的数据在 **"9255关键任务"** Sheet（非 Sheet1/Sheet4）
> - 平台数字化从 **Row 1** 开始（非 Row 2）

### 月份列定位方法

每月运行时，月份列位置可能变化。定位方法：

1. 读取 Row 0（表头行）和 Row 1（月份行）
2. 在 Row 1 中搜索目标月份字符串（如 "4月"）
3. 该字符串所在列索引即为 month_col

```python
# 示例：定位月份列
df = pd.read_excel(filepath, sheet_name='Sheet1', header=None)
month_label = "4月"  # 根据实际月份修改
for col_idx in range(len(df.columns)):
    if month_label in str(df.iloc[1, col_idx]):
        month_col = col_idx
        break
```

### 双行结构读取逻辑

所有部门的月度数据均采用双行结构：

```
Row N:   [序号] [KPI名称] ... [月度目标值]
Row N+1: [空/"实际"] ... [月度实际达成值]
```

```python
# 读取实际达成值的通用逻辑
month_actual = ''
if i + 1 < len(df):
    actual_row = df.iloc[i + 1]
    first_col = str(actual_row.iloc[seq_col]).strip()
    if first_col in ['', 'nan', '空', '实际']:
        month_actual = str(actual_row.iloc[month_col]).strip()
        if month_actual in ['nan', 'None', '空', '-']:
            month_actual = ''
```

### 数字化企划部特殊处理

数字化企划部下设 3 个组，每个组对应一个 Sheet，需分别读取后独立存储：

```python
# 读取企划部时，按 Sheet 分别解析，存储为独立条目
# key 格式: "数字化企划部-IPD推进组", "数字化企划部-流程组", "数字化企划部-数据组"
groups = {
    'IPD推进组': parse_sheet(filepath, 'IPD组KPI', seq_col=1, name_col=3, annual_col=7, month_col=14),
    '流程组': parse_sheet(filepath, '流程组KPI', seq_col=1, name_col=3, annual_col=7, month_col=15),
    '数据组': parse_sheet(filepath, '数据组KPI', seq_col=0, name_col=1, annual_col=5, month_col=12),
}
```

### 数据清洗规则

```python
# 空值判断
invalid_values = ['nan', 'None', '空', '-', '/']

# 清洗函数
def clean_value(val):
    s = str(val).strip()
    return '' if s in invalid_values else s
```

---

## Step 3: 人工审核判断

### ⚠️ 必须人工判断，不可自动判断

自动判断（如关键词匹配、数值比较）经常出错，例如：
- 管报出具时间提前应算达成（自动判断可能因格式不匹配而失败）
- 部分达成但核心目标完成的情况需要人工权衡
- "进行中"可能意味着阶段性目标已达成

### 判断流程

1. 读取原始数据（kpi_data_complete.json）
2. 逐条查看每个 KPI 的：年度目标、月度目标、月度实际达成
3. 人工判断是否达成，并撰写判断理由
4. 将判断结果写入 manual_judgments 字典

### 判断分类

| 状态 | 条件 | judgment 关键词 |
|------|------|-----------------|
| 已达成 | 实际达成 ≥ 月度目标 | 描述性理由 |
| 未达成 | 实际达成 < 月度目标 | 描述性理由 |
| 未分解目标 | 未填写月度目标 | "未分解月度目标" |
| 未填写 | 未填写实际达成 | "未填写实际达成" |

### 判断数据格式

```python
manual_judgments = {
    "部门名称": [
        (True, "判断理由1"),   # (是否达成, 理由)
        (False, "判断理由2"),
        (False, "未分解月度目标，无法确定X月达成情况"),
        # ... 按顺序对应每个 KPI
    ],
    # ...
}
```

### 企划部分组判断

企划部的 3 个组需分别判断：

```python
group_judgments = {
    'IPD推进组': [(True, "..."), (False, "..."), ...],
    '流程组': [(True, "..."), (True, "..."), ...],
    '数据组': [(False, "..."), (True, "..."), ...],
}
```

---

## Step 4: 统一数据格式 (kpi_data_judged.json)

### 数据结构

```json
{
  "部门名称": {
    "dept_name": "部门名称",
    "total": 7,
    "achieved": 3,
    "not_achieved": 2,
    "no_eval": 2,
    "achievement_rate": 42.9,
    "achieved_items": [
      {
        "name": "KPI名称",
        "annual_target": "年度目标",
        "month_target": "月度目标",
        "month_actual": "月度实际达成",
        "reason": "判断理由"
      }
    ],
    "not_achieved_items": [...],
    "no_target_items": [...],
    "kpis": [
      {
        "name": "KPI名称",
        "annual_target": "年度目标",
        "month_target": "月度目标",
        "month_actual": "月度实际达成",
        "is_achieved": true,
        "judgment": "判断理由",
        "group": "组名（仅企划部子组需要）"
      }
    ]
  }
}
```

### 企划部子组存储格式

企划部的 3 个子组以 `"数字化企划部-组名"` 为 key 独立存储：

```json
{
  "数字化企划部-IPD推进组": { ... },
  "数字化企划部-流程组": { ... },
  "数字化企划部-数据组": { ... }
}
```

每个子组的 kpis 中需添加 `"group"` 字段标识所属组别：

```python
kpi['group'] = '流程组'  # 或 'IPD推进组', '数据组'
```

### 达成率计算

```python
achievement_rate = round(achieved / total * 100, 1)
# total 包含所有 KPI（含未分解目标和未填写的）
```

---

## Step 5: HTML 报表生成

### 报表结构（从上到下）

```
┌─────────────────────────────────────┐
│           报告标题头部               │
│  数字化转型中心 X月KPI达成情况报告    │
│  报告日期：YYYY年M月                 │
├─────────────────────────────────────┤
│         总体概况（4个卡片）          │
│  [部门总数] [KPI总项数] [已达成] [未达成] │
├─────────────────────────────────────┤
│       部门达成情况排名（卡片网格）     │
│  按达成率降序排列，颜色编码           │
├─────────────────────────────────────┤
│       重点关注项（左右两栏）          │
│  [达成优秀项]     [需关注项]          │
├─────────────────────────────────────┤
│       各部门KPI明细（表格）          │
│  按排名顺序展示各部门详细KPI          │
└─────────────────────────────────────┘
```

### 企划部排名与明细的特殊逻辑

**排名阶段**：数字化企划部作为**一个整体部门**参与排名
- 达成率 = 三个组达成数之和 / 三个组总数之和
- 达成数、未达成数、无法评估数均为三组求和

**明细阶段**：按**组别分组展示**
- 部门标题下显示 3 个子组（IPD推进组、流程组、数据组）
- 每个子组独立一个表格，带组名标题和该组达成率
- 使用 `.sub-group` 和 `.group-title` CSS 类实现缩进和分组样式

```python
# 合并逻辑伪代码
for dept_name, dept_info in data.items():
    if '数字化企划部-' in dept_name:
        group_short = dept_name.replace('数字化企划部-', '')
        qihua_groups[group_short] = dept_info
    else:
        normal_depts[dept_name] = dept_info

# 合并为整体部门
qihua_total = {
    'name': '数字化企划部',
    'has_groups': True,
    'groups': qihua_groups,  # 保留分组信息
    'total': sum(g['total'] for g in qihua_groups.values()),
    'achieved': sum(g['achieved'] for g in qihua_groups.values()),
    # ...
}
```

### 文本换行处理（nl2br）

**所有文本字段在渲染前必须经过 `nl2br()` 处理**，将 `\n` 替换为 `<br>`：

```python
def nl2br(s):
    """将字符串中的 \\n 替换为 <br>"""
    if not s:
        return s
    return s.replace('\n', '<br>')
```

需处理的字段：
- `name`（KPI名称）
- `annual_target`（年度目标）
- `month_target`（月度目标）
- `month_actual`（月度实际达成）
- `judgment`（判断依据）

> **注意**：KPI 数据中可能包含换行符（如流程组第三项"关键业务流流程在线率\n关键业务流业务在线率\n关键业务流数据联通率"），必须在 HTML 渲染时转换为 `<br>` 才能正确显示。

### 文本截断规则

为保持表格紧凑，长文本需截断：

| 字段 | 最大长度 | 截断后缀 |
|------|----------|----------|
| annual_target | 80 字符 | ... |
| month_target | 50 字符 | ... |
| month_actual | 50 字符 | ... |
| judgment | 40 字符 | ... |

> **注意**：截断在 nl2br() 之后进行，基于字符长度判断。

### 空值显示

- `month_target` 为空时显示 `-`
- `month_actual` 为空时显示 `-`

### 状态判断与样式

```python
if '未分解月度目标' in judgment or '未填写实际达成' in judgment:
    status = '未分解目标' / '未填写'
    status_class = 'status-no-target'
elif is_achieved:
    status = '已达成'
    status_class = 'status-achieved'
else:
    status = '未达成'
    status_class = 'status-not-achieved'
```

### 排名卡片颜色编码

```python
colors = ['#4CAF50', '#8BC34A', '#FFC107', '#FF9800', '#FF5722', '#F44336']
# 按排名顺序分配，第1名绿色，最后一名红色
```

### 亮点区域

- **达成优秀项**（左栏）：从所有部门的 `achieved_items` 收集，最多展示 20 条
- **需关注项**（右栏）：从 `not_achieved_items` + `no_target_items` 收集，最多展示 25 条
- 每条显示：部门名称 - KPI名称 - 判断理由

### 明细表格列定义

| 列名 | 字段 | 说明 |
|------|------|------|
| KPI名称 | name | nl2br 处理 |
| 年度目标 | annual_target | nl2br + 截断80字 |
| X月目标 | month_target | nl2br + 截断50字，空值显示"-" |
| X月达成 | month_actual | nl2br + 截断50字，空值显示"-" |
| 状态 | status | 已达成/未达成/未分解目标/未填写 |
| 判断依据 | judgment | nl2br + 截断40字 |

---

## Step 6: PNG 导出

### 配置

```python
CHROMIUM_PATH = r"C:\Users\17603\AppData\Local\ms-playwright\chromium-1217\chrome-win64\chrome.exe"
VIEWPORT_WIDTH = 1400
VIEWPORT_HEIGHT = 900
```

### 导出逻辑

```python
async with async_playwright() as p:
    browser = await p.chromium.launch(
        executable_path=CHROMIUM_PATH,
        headless=True,
        args=["--hide-scrollbars", "--disable-gpu", "--no-sandbox"]
    )
    page = await browser.new_page(viewport={"width": 1400, "height": 900})
    await page.goto(f"file:///{html_path}", wait_until="networkidle")
    await page.wait_for_timeout(2000)  # 等待渲染完成
    await page.screenshot(path=png_path, full_page=True)
    await browser.close()
```

> **关键参数**：
> - `wait_until="networkidle"`：确保所有资源加载完成
> - `wait_for_timeout(2000)`：额外等待 2 秒确保 CSS 渲染
> - `full_page=True`：截取完整长页面
> - `--hide-scrollbars`：隐藏滚动条，避免截图边缘出现白条

---

## 完整 CSS 样式

### 整体布局

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
}
.container {
    max-width: 1400px;
    margin: 0 auto;
    background: white;
    border-radius: 16px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    overflow: hidden;
}
```

### 头部

```css
.header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 40px;
    text-align: center;
}
.header h1 { font-size: 32px; margin-bottom: 10px; }
.header .subtitle { font-size: 16px; opacity: 0.9; }
```

### 概况卡片

```css
.summary {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    padding: 30px 40px;
    background: #f8f9fa;
}
.summary-card {
    background: white;
    padding: 20px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
.summary-card .number { font-size: 36px; font-weight: bold; color: #667eea; }
.summary-card .label { color: #666; margin-top: 5px; }
```

### 排名卡片

```css
.section { padding: 30px 40px; }
.section-title {
    font-size: 24px;
    color: #333;
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 3px solid #667eea;
}
.ranking {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}
.dept-card {
    background: white;
    border-radius: 12px;
    padding: 20px;
    border-left: 5px solid;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    transition: transform 0.2s;
}
.dept-card:hover { transform: translateY(-2px); }
.dept-name { font-size: 16px; font-weight: bold; color: #333; margin-bottom: 8px; }
.dept-rate { font-size: 28px; font-weight: bold; color: #667eea; }
.dept-detail { color: #666; font-size: 14px; margin-top: 5px; }
.dept-unfilled { color: #999; font-size: 12px; margin-top: 3px; }
```

### 亮点区域

```css
.highlights {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
}
.highlight-box {
    background: #f8f9fa;
    border-radius: 12px;
    padding: 20px;
}
.highlight-box h3 {
    color: #333;
    margin-bottom: 15px;
    display: flex;
    align-items: center;
    gap: 8px;
}
.highlight-box.good h3::before { content: "\2713"; color: #4CAF50; font-weight: bold; }
.highlight-box.warning h3::before { content: "\26A0"; color: #FF9800; }
.highlight-item {
    background: white;
    padding: 12px;
    margin-bottom: 10px;
    border-radius: 8px;
    border-left: 4px solid;
}
.highlight-item.good { border-left-color: #4CAF50; }
.highlight-item.warning { border-left-color: #FF9800; }
.highlight-item .reason { color: #666; font-size: 12px; margin-top: 5px; }
```

### 明细表格

```css
.dept-section { margin-bottom: 30px; }
.dept-section h3 { color: #667eea; margin-bottom: 15px; font-size: 20px; }
.dept-section .dept-summary { color: #666; font-size: 14px; font-weight: normal; }
.kpi-table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    font-size: 13px;
}
.kpi-table th {
    background: #667eea;
    color: white;
    padding: 10px 8px;
    text-align: left;
    font-weight: 600;
}
.kpi-table td {
    padding: 10px 8px;
    border-bottom: 1px solid #eee;
    vertical-align: top;
}
.kpi-table tr:hover { background: #f8f9fa; }
.kpi-table td:nth-child(2) { max-width: 150px; }
.kpi-table td:nth-child(3) { max-width: 120px; }
.kpi-table td:nth-child(4) { max-width: 120px; }
.kpi-table .judgment { color: #888; font-size: 11px; max-width: 180px; }
```

### 状态样式

```css
.status-achieved { color: #4CAF50; font-weight: bold; }
.status-not-achieved { color: #F44336; }
.status-no-target { color: #999; }
.status-no-data { color: #FF9800; }
```

### 企划部分组样式

```css
.sub-group {
    margin-bottom: 20px;
    margin-left: 10px;
    padding-left: 15px;
    border-left: 3px solid #e0e0e0;
}
.group-title {
    color: #555;
    margin-bottom: 10px;
    font-size: 16px;
}
.group-title .dept-summary { color: #888; font-size: 13px; font-weight: normal; }
```

### 响应式

```css
@media (max-width: 768px) {
    .summary { grid-template-columns: repeat(2, 1fr); }
    .highlights { grid-template-columns: 1fr; }
}
```

---

## 每月运行操作清单

### 1. 确认数据更新

- 确认各部门已在飞书「部门级KPI」文件夹更新当月数据
- 文件名和文件夹路径保持不变

### 2. 下载数据文件

```bash
# 进入工作目录
cd <workspace>

# 下载各部门文件（Token 参见上方表格）
lark-cli drive +download <token> --output <部门名>.xlsx
```

### 3. 确认月份列位置

每月数据更新后，月份列可能偏移。需检查：
- 读取 Row 1，找到目标月份（如 "5月"）所在列索引
- 更新 extract_all_kpi_complete.py 中对应部门的 month_col

### 4. 运行数据提取

```bash
python extract_all_kpi_complete.py
```

验证输出：
- 运营数字化：7 项
- IT服务：7 项
- 基础架构：7 项
- 数字化企划部：15 项（IPD 6 + 流程 6 + 数据 3）
- 平台数字化：7 项
- 产品数字化：6 项
- 信息安全管理部：6 项

> **如果数量不符，需逐行检查原始数据，确认是否有空行、合并单元格或格式变化。**

### 5. 人工审核判断

- 打开 kpi_data_complete.json
- 逐条对比每个 KPI 的月度目标和实际达成
- 更新 manual_judge.py 中的 manual_judgments 字典
- 运行 `python manual_judge.py`
- 对企划部运行 `python judge_qihua_groups.py`
- 对信息安全管理部运行 `python judge_info_security.py`

### 6. 生成报表

```bash
python gen_report_final_v2.py
python html_to_png_pw3.py
```

### 7. 验证报表

- 检查 HTML 报表在浏览器中显示正常
- 检查 PNG 长图完整性
- 重点检查：
  - 各部门 KPI 数量是否正确
  - 达成率计算是否准确
  - 企划部是否作为一个整体排名
  - 企划部明细是否按组分组展示
  - 含换行符的文本是否正确显示
  - 状态标签颜色是否正确

---

## 故障排除

### 问题 1：Playwright 浏览器启动失败

```bash
python -m playwright install chromium
```

### 问题 2：lark-cli 未安装或未登录

```bash
npm install -g @larksuite/cli
lark-cli auth login
```

### 问题 3：数据读取数量不符

**检查步骤**：
1. 确认 xlsx 文件已正确下载（非空、非旧版本）
2. 用 Excel 打开确认 Sheet 名称和行数
3. 检查序号列（seq_col）是否正确
4. 检查是否有空行或合并单元格干扰
5. 检查起始行（start_row）是否正确

### 问题 4：换行符显示为文字 `\n`

**原因**：数据中的 `\n` 未被转换为 HTML `<br>`

**解决**：确保 gen_report_final_v2.py 中所有文本字段都经过 `nl2br()` 处理

### 问题 5：企划部在排名中被拆分为多个部门

**原因**：数据中企划部子组的 key 格式不是 `"数字化企划部-"` 开头

**解决**：确保 kpi_data_judged.json 中企划部子组的 key 为 `"数字化企划部-IPD推进组"` 等格式

### 问题 6：PNG 截图不完整或有白边

**解决**：
- 增加 `wait_for_timeout` 时间（如 3000ms）
- 确认 `--hide-scrollbars` 参数已设置
- 检查 HTML 中是否有溢出元素

---

## 版本历史

- **v1.0** (2026-05-13): 初始版本，支持 6 部门标准分析
- **v2.0** (2026-05-18): 重大更新
  - 数据源从飞书原生表格改为 xlsx 文件（pandas 解析）
  - 新增信息安全管理部（共 7 个部门）
  - 企划部支持按组分组展示（IPD推进组/流程组/数据组）
  - 排名中企划部作为整体，明细中按组分组
  - 达成判断改为人工逐条审核（manual_judgments）
  - 新增 nl2br() 文本换行处理
  - 新增判断依据列
  - 完善各部门列位置映射表
  - 完整 CSS 样式文档化

## 作者与维护

- 创建者：数字化转型中心
- 最后更新：2026-05-18
- 适用范围：月度/季度 KPI 分析报告
