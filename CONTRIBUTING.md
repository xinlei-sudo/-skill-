# 贡献指南

感谢你对 Paper Skills 项目的关注！我们欢迎各种形式的贡献。

## 如何贡献

### 1. 报告问题

如果你发现了 Bug 或有改进建议，请通过 GitHub Issues 提交，并包含以下信息：
- 问题描述
- 复现步骤
- 期望行为
- 实际行为
- 截图（如适用）

### 2. 提交新功能

如果你有新的论文类型或功能建议：
1. 先创建 Issue 讨论
2. 获得认可后开始开发
3. 提交 Pull Request

### 3. 贡献代码

#### 开发流程

1. Fork 本仓库
2. 创建你的特性分支：`git checkout -b feature/your-feature`
3. 提交你的更改：`git commit -m 'Add some feature'`
4. 推送到分支：`git push origin feature/your-feature`
5. 创建一个 Pull Request

#### 代码规范

- 使用 Markdown 格式
- 中文内容使用简体中文
- 英文内容使用正确的语法
- 保持格式一致

### 4. 贡献新的论文类型

如果你想添加新的论文类型 Skill：

1. 在 `skills/` 目录下创建新文件夹
2. 创建 `SKILL.md` 文件，包含：
   - 触发条件
   - 论文结构
   - 格式规范
   - 写作要点
   - 常见问题
3. 更新 README.md
4. 提交 Pull Request

#### Skill 文件模板

```markdown
# [论文类型] Skill

## 触发条件
当用户需要撰写...时触发。

## 论文结构
[详细结构]

## 格式规范
[字体字号、页面设置等]

## 写作要点
[各部分写作建议]

## 常见问题
[问题及解决方法]

## 提交检查清单
- [ ] 检查项1
- [ ] 检查项2
```

### 5. 贡献模板文件

如果你有 Word 或 LaTeX 模板：
1. 放在对应的 Skill 目录下
2. 命名为 `template.docx` 或 `template.tex`
3. 在 SKILL.md 中说明使用方法

## 提交规范

### Commit Message 格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

#### Type 类型
- `feat`: 新功能
- `fix`: 修复 Bug
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建/工具相关

#### 示例

```
feat(lab-report): 添加物理实验报告模板

- 新增物理实验报告的 SKILL.md
- 包含实验原理、数据记录、误差分析等部分
- 添加常见问题解答

Closes #12
```

## 代码审查

所有 Pull Request 需要经过代码审查：
- 检查内容准确性
- 检查格式规范性
- 检查是否有遗漏

## 行为准则

- 尊重每一位贡献者
- 接受建设性的批评
- 专注于对社区最有利的事情
- 对其他社区成员表示同理心

## 联系方式

如有问题，请通过以下方式联系：
- GitHub Issues
- Email: your-email@example.com

感谢你的贡献！
