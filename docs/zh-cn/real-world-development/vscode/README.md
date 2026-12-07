---
slug: zh-cn/real-world-development/vscode
title: "VS Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 中的 **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** 将 GitHub Copilot 带入你日常使用的代码编辑器。在 Visual Studio Code（和 GitHub Codespaces）中，你将使用智能体模式操作 Copilot Chat，通过 MCP 连接外部工具，并使用自定义智能体——所有操作都在 IDE 中完成，无需离开编辑器，Copilot 还能查看你的文件、终端和问题。

你将先添加自定义指令并观察 Copilot 如何遵循指令，然后使用智能体模式跨用户界面、数据层和测试构建筛选功能。接着连接 Playwright MCP 服务器，让 Copilot 操控浏览器测试功能，再创建拉取请求。最后，你将审查并使用无障碍自定义智能体，然后监控、指导并迭代 Copilot 的更改——所有操作都无需离开编辑器。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 自定义指令][ex1] | 上下文 | 在 VS Code 中添加并验证自定义指令 |
| [2. 智能体模式][ex2] | 代码生成 | 使用智能体模式构建筛选功能 |
| [3. 使用 Playwright 的 MCP][ex3] | 外部工具 | 使用 Playwright MCP 服务器在浏览器中测试功能 |
| [4. 自定义智能体][ex4] | 专用智能体 | 审查并使用自定义智能体 |
| [5. 管理智能体][ex5] | 监控 | 监控并指导智能体会话 |
| [6. 迭代][ex6] | 审查 | 在本地审查 Copilot 的工作并选择后续步骤 |
| [可选：集成 Foundry][foundry-toolkit] | AI 智能体 | 使用 VS Code 和 Foundry Toolkit，通过三个模块准备模型、部署智能体并将其连接到网站 |

## 先决条件

参加本研讨会前，请确保具备以下条件：

- [ ] 拥有 GitHub 帐户，并订阅有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 有权使用 GitHub Codespaces

> [!TIP]
> 没有付费计划？已验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此你可以完成所有工作流。

[callout-student-plan-education]: https://github.com/education/students
## 开始学习

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
