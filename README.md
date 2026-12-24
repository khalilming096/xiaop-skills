# xiaop-skills

面向公务员考试（国考 / 省考 / 联考）行测科目的 Agent / Codex Skills 合集，整理了小P老师考场实战解题思路，核心理念是：

> **看问法和选项 → 判题型/定方向 → 找最短破口 → 借选项排除 → 最小验证 → 够用即停**

## 包含的 Skills

| 目录 | 名称 | 覆盖范围 |
| :--- | :--- | :--- |
| `xiaop-data-analysis/` | **小P资料分析** | 基期/现期、增长量与增长率、比重及百分点变化、混合增长率与线段法、分式比较与误差控制、年均增长、贡献率与拉动增长、容斥与假设代入、共同标杆与快速心算、常见时间/单位/措辞坑位 |
| `xiaop-quantitative-reasoning/` | **小P数量关系** | 方程、和差倍比、经济利润、工程、行程、溶液、容斥、最值、排列组合、概率、周期余数日期、平面与立体几何及数字推理；强调 15 秒判型、取舍策略、选项先行与整数性质排除 |
| `xiaop-judgment-reasoning/` | **小P判断推理** | 形式逻辑（直言/联言/选言/假言）、真假话、组合排列、加强削弱与因果论证、逻辑谬误、类比推理、定义判断、图形规律、拼合、六面体、立体图推、视图与截面 |

## 目录结构

```text
xiaop-skills/
├── README.md
├── xiaop-data-analysis/
│   ├── README.md
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── methods.md
│       └── quick-reference.md
├── xiaop-quantitative-reasoning/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── cycles-geometry-special.md
│       ├── equations-ratios-applications.md
│       ├── number-sequences-calculation.md
│       └── sets-extremes-counting.md
└── xiaop-judgment-reasoning/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── analogy-definition.md
        ├── argumentation.md
        ├── formal-logic-arrangement.md
        └── graphics-spatial.md
```

## 安装使用

### 克隆到 Codex / Agent skills 目录

**macOS / Linux：**

```bash
git clone https://github.com/khalilming096/xiaop-skills.git /tmp/xiaop-skills
cp -r /tmp/xiaop-skills/xiaop-* ~/.codex/skills/
rm -rf /tmp/xiaop-skills
```

**Windows (PowerShell)：**

```powershell
git clone https://github.com/khalilming096/xiaop-skills.git "$env:TEMP\xiaop-skills"
Copy-Item "$env:TEMP\xiaop-skills\xiaop-*" "$HOME\.codex\skills\" -Recurse -Force
Remove-Item "$env:TEMP\xiaop-skills" -Recurse -Force
```

> 如使用其他支持 `SKILL.md` 的 Agent 工具，将对应 `xiaop-*` 目录复制到该工具的 skills 目录即可。

### 单独启用某一个 Skill

重启客户端或开启新对话后，即可按名称调用：

```text
请用 $xiaop-data-analysis 做这道题，优先结合选项给出考场最快路线。
```

```text
请用 $xiaop-quantitative-reasoning 帮我分析这道题值不值得做、怎么快速排除。
```

```text
请用 $xiaop-judgment-reasoning 找这道题的破题口并给出稳妥验证步骤。
```

## 说明

本仓库为根据公开学习材料整理的非官方方法总结，旨在将解题思路转化为可调用的考场决策流程，不包含原始讲义、题册或 PDF 文件。
