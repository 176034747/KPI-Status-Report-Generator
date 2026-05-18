# KPI 月度达成分析工具包

本工具包配合 `skill.md` 使用，包含运行 KPI 月度分析报表所需的全部 Python 脚本。

## 目录结构

```
kpi_analysis_package/
├── skill.md                    # 完整操作手册（主文档）
├── README.md                    # 本文件
├── scripts/
│   ├── extract_all_kpi_complete.py   # Step 2: 从 xlsx 提取所有部门 KPI 数据
│   ├── manual_judge.py               # Step 3: 人工审核判断（6个原始部门）
│   ├── judge_qihua_groups.py         # Step 3: 企划部3组独立判断
│   ├── judge_info_security.py        # Step 3: 信息安全管理部判断
│   ├── gen_report_final_v2.py         # Step 5: 生成 HTML 报表
│   ├── html_to_png_pw3.py             # Step 6: 导出 PNG 长图
│   └── fix_newlines.py                # 工具: 修复 KPI 名称中的换行符
└── data/                         # （运行时自动生成/填充）
    ├── *.xlsx                    # 各部门原始数据文件
    ├── kpi_data_complete.json    # 提取后的原始数据
    └── kpi_data_judged.json      # 人工审核后的判断数据
```

## 快速开始

详见 `skill.md` 的「每月运行操作清单」章节。基本流程：

```bash
# 1. 下载 xlsx 文件到 data/ 目录

# 2. 提取数据
python scripts/extract_all_kpi_complete.py

# 3. 人工审核判断（需手动编辑 manual_judge.py 等文件）
python scripts/manual_judge.py
python scripts/judge_qihua_groups.py
python scripts/judge_info_security.py

# 4. 生成报表
python scripts/gen_report_final_v2.py
python scripts/html_to_png_pw3.py
```

## 运行环境

```bash
pip install pandas openpyxl playwright
python -m playwright install chromium
npm install -g @larksuite/cli
```

## 脚本说明

| 脚本 | 用途 | 依赖数据 |
|------|------|----------|
| extract_all_kpi_complete.py | 从 xlsx 提取原始 KPI | data/*.xlsx |
| manual_judge.py | 6个部门人工判断 | kpi_data_complete.json |
| judge_qihua_groups.py | 企划部3组判断 | qihua_by_group.json + kpi_data_judged.json |
| judge_info_security.py | 信息安全判断 | info_security_kpi.json + kpi_data_judged.json |
| gen_report_final_v2.py | 生成 HTML | kpi_data_judged.json |
| html_to_png_pw3.py | 导出 PNG | KPI_XX月达成情况报告.html |
| fix_newlines.py | 修复换行符 | kpi_data_judged.json |

## 注意事项

- 所有脚本使用**相对路径**访问数据，运行时需在 `kpi_analysis_package/` 目录下执行
- `gen_report_final_v2.py` 和 `html_to_png_pw3.py` 中的路径需要根据实际部署目录调整
- `html_to_png_pw3.py` 中的 Chromium 路径需要根据本机安装位置修改
