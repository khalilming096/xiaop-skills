# 小P资料分析 Codex Skill

一个面向公务员考试“资料分析”题的 Codex skill，整理了小P老师强调的考场解题体系：

> 看问法和选项 → 判方向 → 定范围 → 用选项 → 粗算 → 必要时只精修一步

## 能做什么

- 基期、现期、增长量与增长率
- 比重及百分点变化
- 混合增长率与线段法
- 分式比较与误差控制
- 年均增长
- 贡献率与拉动增长
- 容斥、假设代入
- 选项排除、共同标杆与快速心算
- 常见单位、措辞和时间坑位

## 安装

将仓库克隆到 Codex 的个人 skills 目录：

```bash
git clone https://github.com/Suny0u17g/xiaop-data-analysis-skill.git ~/.codex/skills/xiaop-data-analysis
```

如果目标目录已经存在，可以进入目录更新：

```bash
cd ~/.codex/skills/xiaop-data-analysis
git pull
```

Windows PowerShell 也可以使用：

```powershell
git clone https://github.com/Suny0u17g/xiaop-data-analysis-skill.git "$HOME\.codex\skills\xiaop-data-analysis"
```

重新启动 Codex 或开启新任务后，即可在可用 skills 中看到 `xiaop-data-analysis`。

## 调用示例

```text
请用 $xiaop-data-analysis 做这道题，按普通人考场最快方法，优先结合选项。
```

```text
使用 $xiaop-data-analysis，只告诉我这道题的20秒做法和避坑点。
```

## 文件结构

```text
xiaop-data-analysis/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── methods.md
    └── quick-reference.md
```

## 说明

这是根据学习材料整理的非官方方法总结，重点是把知识转化为可调用的考场决策流程。仓库不包含原始讲义、题册或 PDF 文件。
