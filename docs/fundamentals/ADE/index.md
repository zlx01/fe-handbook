# ADE

`Agentic Development Environment`

一个 ADE 可以内置或集成多个 Coding Agent，而 Coding Agent 也可以脱离 ADE 独立运行。

![ade](./assets/ade.svg)

## 对比Coding Agent

| 对比维度      | Agentic Development Environment | Coding Agent                   |
| ------------- | ------------------------------- | ------------------------------ |
| 中文名称      | 智能体开发环境                  | 编码智能体                     |
| 产品定位      | 综合开发工作空间                | 自主编码执行工具               |
| 核心对象      | 人、Agent 与开发环境的协作      | 开发任务的执行                 |
| 产品形态      | IDE、桌面应用、Web 工作空间     | CLI、IDE 插件、云端 Agent、SDK |
| 代码编辑      | 通常提供可视化操作界面          | 通过工具直接修改代码           |
| 任务执行      | 管理、分配、审查开发任务        | 分析、规划、编码、测试         |
| 多 Agent 协作 | 可以提供统一调度和管理          | 可以独立执行，也可以协作       |
| 人机交互      | 工作空间、编辑器、任务面板      | 自然语言、命令行、API          |
| 独立运行      | 通常集成 Agent 能力             | 可以脱离 IDE 运行              |

## Agentic IDE（智能体 IDE）

保留传统 IDE 的代码编辑能力，在此基础上深度集成 Agent。

| 产品                                                         | 厂商           | 核心特点                                |                    |
| ------------------------------------------------------------ | -------------- | --------------------------------------- | ------------------ |
| [Cursor](https://cursor.com/)         | Anysphere      | AI 代码编辑、Agent、并行开发            | 基于VSCode开源内核 |
| [Windsurf / Devin Desktop](https://devin.ai/) | Cognition      | Cascade Agent、开发任务管理             | 基于VSCode开源内核 |
| [Kiro](https://kiro.dev/)             | AWS            | 规范驱动开发（Spec-Driven Development） | 基于VSCode开源内核 |
| [TRAE](https://www.trae.ai/)          | 字节跳动       | AI IDE、Agent 驱动开发                  | 基于VSCode开源内核 |
| [CodeBuddy](https://www.codebuddy.cn/)                       | 腾讯           | IDE、插件、CLI全                        | 基于VSCode开源内核 |
| [Antigravity](https://antigravity.google/) | Google         | Agent 优先、编辑器与浏览器协作          | 基于VSCode开源内核 |
| [Zed](https://zed.dev/)               | Zed Industries | 高性能编辑器、Agent 集成                | Rust 写的          |

## Agentic Workspace（智能体工作空间）

弱化传统代码编辑器，主要负责 Agent 调度、并行任务、环境隔离和成果审查。这类产品更符合狭义上的 ADE 定义。

| 产品                                                         | 厂商   | 核心特点                     |
| ------------------------------------------------------------ | ------ | ---------------------------- |
| [Codex App](https://openai.com/codex/) | OpenAI | 并行任务、Worktree、代码审查 |
| [Antigravity](https://antigravity.google/) | Google | Agent Manager、多 Agent 管理 |
| [Warp](https://www.warp.dev/)         | Warp   | 终端驱动的 Agent 开发环境    |

## Coding Agent

| 产品                                                         | 厂商      | 主要产品形态        |
| ------------------------------------------------------------ | --------- | ------------------- |
| [Claude Code](https://code.claude.com/) | Anthropic | CLI、IDE 集成       |
| [Codex CLI](https://github.com/openai/codex) | OpenAI    | CLI                 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Google    | CLI                 |
| [Antigravity CLI](https://antigravity.google/) | Google    | CLI                 |
| [OpenCode](https://opencode.ai/)      | 开源项目  | CLI、桌面端、SDK    |
| [GitHub Copilot](https://github.com/features/copilot) | GitHub    | IDE 插件、CLI、云端 |
| [Devin](https://devin.ai/)            | Cognition | 自主软件工程智能体  |
| [Cline](https://cline.bot/)           | Cline     | IDE 插件、CLI       |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 阿里巴巴  | CLI                 |
| [Junie](https://www.jetbrains.com/junie/) | JetBrains | IDE 集成            |

## AI 编程工具的发展阶段

![ide演化](./assets/编程工具的发展阶段.png)

**Cursor vs Claude Code vs Codex**，这三个基本代表了 **IDE-first、Terminal-first、Agent-first** 三条路线。

