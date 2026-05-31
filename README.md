# 论文写作技能集 · Paper Skills

> 让 Claude Code AI Agent 帮你撰写学术论文的技能集合

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-8-blue)]()

## 简介

一套 Claude Code 学术写作技能，覆盖本科至研究生常见论文类型。每条技能定义了**触发条件 + 结构模板 + 格式规范 + 写作策略**，AI 按国标格式自动输出。

## 支持的论文类型

| 技能 | 适用场景 | 字数 |
|------|----------|------|
| [本科毕业论文](skills/undergraduate-thesis/SKILL.md) | 四年制本科毕业设计 | 8000+ |
| [课程论文](skills/course-paper/SKILL.md) | 各门课程期末作业 | 2000-5000 |
| [实验报告](skills/lab-report/SKILL.md) | 理工科实验课程 | 视要求 |
| [课程设计报告](skills/course-design/SKILL.md) | 工程类项目设计 | 3000-8000 |
| [开题报告](skills/opening-report/SKILL.md) | 毕业设计前期论证 | 3000-5000 |
| [文献综述](skills/literature-review/SKILL.md) | 研究领域现状梳理 | 3000-8000 |
| [期刊论文](skills/journal-paper/SKILL.md) | 学术期刊投稿 | 5000-10000 |
| [学位论文](skills/degree-thesis/SKILL.md) | 硕士/博士毕业 | 2万-10万 |

## 使用方式

在 Claude Code 中说出对应的触发词即可：

| 你说 | AI 自动做 |
|------|----------|
| `帮我写本科毕业论文` | 生成完整论文框架 + 正文 |
| `写课程论文` | 按标准格式生成结课论文 |
| `写实验报告` | 生成含表格的标准实验报告 |
| `写开题报告` | 选题论证 + 文献综述 + 进度表 |
| `写文献综述` | 按主题梳理国内外研究 |

## 格式规范

遵循国标：

| 标准号 | 说明 |
|--------|------|
| GB/T 7713.2-2022 | 学术论文编写规则 |
| GB/T 7714-2015 | 参考文献著录规则 |

### 排版速查

- **题目**：黑体二号居中
- **一级标题**：黑体四号
- **正文**：宋体小四，行距 20 磅
- **页边距**：上 2.5 下 2.5 左 3.0 右 2.5 cm
- **参考文献**：宋体五号，GB/T 7714 格式

## 安装

```bash
git clone https://github.com/xinlei-sudo/-skill-.git
```

## 项目结构

```
- skill -/
├── README.md
├── LICENSE
├── standards/
│   ├── GB-T-7713.2-2022-学术论文.md
│   └── GB-T-7714-2015-参考文献.md
└── skills/
    ├── undergraduate-thesis/SKILL.md
    ├── course-paper/SKILL.md
    ├── lab-report/SKILL.md
    ├── course-design/SKILL.md
    ├── opening-report/SKILL.md
    ├── literature-review/SKILL.md
    ├── journal-paper/SKILL.md
    └── degree-thesis/SKILL.md
```

## 参考标准

- GB/T 7713.2-2022 学术论文编写规则
- GB/T 7714-2015 信息与文献 参考文献著录规则
- GB/T 15834-2011 标点符号用法
- GB/T 15835-2011 出版物上数字用法

## 许可

MIT License
