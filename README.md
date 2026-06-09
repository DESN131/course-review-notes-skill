# Course Review Notes Skill

一个用于根据课程讲义生成中文复习笔记的 AI Agent Skill。

GitHub 仓库：[DESN131/course-review-notes-skill](https://github.com/DESN131/course-review-notes-skill)

该 Skill 会在首次调用时扫描当前项目中的 PDF、PPT 或 PPTX 讲义，并创建课程专用的 `AGENTS.md`。这个文件会记录讲义映射、笔记格式、内容范围、详细程度、生成流程和当前进度。之后生成每周或每节课的笔记时，AI Agent 只需读取项目中的 `AGENTS.md`，不需要再次调用本 Skill。

## 功能特点

- 自动发现并整理课程讲义
- 建立 Week/Lecture 与讲义文件的映射
- 创建可供后续 Agent 持续使用的 `AGENTS.md`
- 按讲义内容生成详细的中文 Markdown 复习笔记
- 保留必要的英文术语、产品名、配置项和代码标识符
- 将重要图表、架构和流程转换为文字说明或 ASCII 流程图
- 为笔记补充核心对比、常见错误、速查表和自测题
- 在每次完成笔记后更新项目进度

## 安装

推荐直接让支持 Agent Skills 的 AI Agent 完成安装。将下面的 Prompt 发给 AI Agent：

```text
请从 https://github.com/DESN131/course-review-notes-skill 安装 course-review-notes skill。

请先检查你当前环境中 Agent Skills 的安装规范和技能目录，然后：
1. 克隆或下载该仓库；
2. 将包含 SKILL.md 和 agents/openai.yaml 的完整 skill 目录安装到你的用户级 skills 目录；
3. 确保安装后的 skill 名称为 course-review-notes；
4. 验证你能够识别并调用 $course-review-notes；
5. 告诉我最终安装路径和验证结果。
```

如果已经下载了本项目，也可以让 AI Agent 从本地目录安装：

```text
请将本地目录 <course-review-notes-skill 的绝对路径> 安装为 course-review-notes skill。

请先检查你当前环境中 Agent Skills 的安装规范和技能目录，复制安装所需的完整目录结构，并验证你能够识别和调用 $course-review-notes。不要修改源项目文件。
```

安装完成后，建议重新打开会话，使 AI Agent 重新加载 Skill 列表。

## 使用方式

### 使用前准备

- 将同一门课程的讲义放在同一个项目目录中。
- 支持的主要讲义格式为 PDF、PPT 和 PPTX。
- 确保 AI Agent 具备读取或渲染对应文件格式的本地工具。
- 如果项目中包含多门课程，请在首次 Prompt 中明确指定要初始化的课程。

### 第一步：首次调用 Skill，初始化课程项目

将课程讲义放入同一个课程项目目录。讲义可以位于根目录，也可以放在 `slides/`、`lectures/`、`ppt/`、`course-materials/` 或 `materials/` 等子目录中。

在该课程项目目录中首次调用 Skill：

```text
请使用 $course-review-notes 初始化当前课程的复习笔记项目。扫描所有课程讲义，建立 Week/Lecture 映射，并创建详细的 AGENTS.md。暂时不要生成每周笔记。
```

首次调用的主要目标是创建课程专用的 `AGENTS.md`。它是后续笔记生成任务的持久化项目规范，会记录：

- 课程目标与讲义位置
- 内容范围和禁止扩展的边界
- 笔记所需的详细程度
- 固定生成与验证流程
- 文件命名规则
- Week/Lecture 与讲义文件映射
- 已完成和待完成的笔记进度
- 可供后续笔记参考的质量标准
- 无法完整读取的讲义、待确认映射和其他阻塞项

如果没有找到支持的讲义文件，Skill 应停止初始化并说明已检查的位置，而不是创建基于猜测的 `AGENTS.md`。如果讲义映射不确定，Skill 会在 `AGENTS.md` 中明确标记，避免后续使用错误讲义生成笔记。

首次调用时也可以要求立即生成某一周的笔记：

```text
请使用 $course-review-notes 初始化当前课程的复习笔记项目，创建 AGENTS.md，并生成 Week 1 的详细复习笔记。
```

### 第二步：分别生成每周笔记，不再调用 Skill

完成初始化后，后续请求不需要再次调用 `$course-review-notes`。AI Agent 应直接读取当前课程项目中的 `AGENTS.md`，并按照其中保存的讲义映射、生成流程和质量要求工作。

例如：

```text
请读取当前项目的 AGENTS.md，并按照其中的要求生成 Week 2 的详细复习笔记。完成后更新 AGENTS.md 中的进度。
```

```text
请读取 AGENTS.md，生成 Lecture 5 的复习笔记。严格使用对应讲义作为主要来源，并完成其中规定的全部验证步骤。
```

建议每次只生成一周或一节课的笔记，以便 AI Agent 完整读取讲义、检查重要图表，并维持稳定的笔记质量。

## 推荐的课程项目结构

```text
my-course/
├── AGENTS.md
├── slides/
│   ├── week01.pdf
│   ├── week02.pdf
│   └── week03.pptx
├── week1_L1_topic.md
├── week2_L2_topic.md
└── ...
```

其中，`AGENTS.md` 由首次调用 Skill 时生成；每周笔记则在后续独立任务中逐一生成。

## 工作流说明

```text
安装 Skill
    ↓
首次调用 $course-review-notes
    ↓
扫描讲义并创建 AGENTS.md
    ↓
后续任务读取 AGENTS.md
    ↓
逐周生成笔记并更新进度
```

Skill 仅负责建立可重复执行的课程笔记工作流。完成初始化后，项目中的 `AGENTS.md` 将成为后续 AI Agent 的主要指令来源。

## 文件说明

- `SKILL.md`：Skill 的完整行为规范和工作流
- `agents/openai.yaml`：Skill 的显示名称、简介和默认 Prompt
- `README.md`：项目介绍、安装和使用说明

## 适用场景

该 Skill 适合以下情况：

- 课程资料按 Week 或 Lecture 组织
- 需要从 PDF、PPT 或 PPTX 讲义生成复习笔记
- 希望笔记主要使用中文，同时准确保留英文术语
- 希望不同会话或不同 AI Agent 能持续按照统一规范生成笔记
- 希望严格限制笔记范围，避免加入与讲义或考试无关的扩展内容
