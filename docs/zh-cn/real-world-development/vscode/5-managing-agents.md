---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

使用 GitHub Copilot 智能体模式时，它会自主工作——探索代码库、提出更改建议、编辑文件并运行命令。由于 Copilot Chat 在你的计算机上实时工作，因此 VS Code 会显示每一次工具调用和每一项文件修改。你可以在聊天中查看每个差异，接受或拒绝单项更改，并通过后续提示引导对话，在不离开编辑器的情况下完善或扩展工作。

本练习将学习如何：

- 实时监控无障碍智能体的工作。
- 审查并接受建议的文件修改。
- 在会话进行时指导智能体，除了高对比度模式外再添加浅色模式切换功能。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了另一个要求——为觉得默认主题太暗的用户添加浅色模式切换功能。无需从头开始新对话，你可以指导现有会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和建议的修改。每项文件修改都会在聊天中内嵌显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中打开的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容，查看每次工具调用。你会看到文件读取、文件修改以及它请求运行的终端命令。
3. 智能体建议修改文件时，差异会内嵌显示：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看智能体在本次会话中修改的全部文件。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你信任的命令。

5. 等待智能体完成高对比度模式。完成后应会显示总结其更改的消息。

## 指导智能体添加浅色模式

现在高对比度模式已经就绪，可以在同一对话中继续添加浅色模式切换功能。由于继续使用同一聊天会话，智能体会保留之前工作的全部上下文，包括修改的组件、使用的样式方案和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会继续之前的工作，探索已有更改，并提出添加浅色模式的修改。
3. 按照处理高对比度模式的方式审查每项新修改。对每个差异选择 **Keep** 或 **Undo**。
4. 如果智能体的实现方向不符合你的预期（例如尝试重构你不喜欢的切换 UI），可以选择聊天输入框旁边的 **Stop** 按钮停止任务，然后发送补充说明。

> [!TIP]
> 指导正在进行的会话比从头开始更快。可以使用后续提示提出调整要求（“简化 CSS——使用 CSS 变量，不要重复选择器”）、纠正方向（“不要添加第三个开关，将浅色模式整合到现有设置面板中”），或扩展范围（“为两个切换功能都添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看已更改文件的完整列表。应能看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改的文件并逐一查看差异。确认自定义智能体遵循了无障碍模式——ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储持久化设置。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课中会发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 智能体模式监控并指导正在进行的会话——逐项审查文件修改、接受或拒绝更改，并通过后续提示扩展工作，同时保留上下文。

本课探索了以下内容：

- 实时监控智能体的工作。
- 接受或拒绝单项文件修改。
- 使用后续提示指导正在进行的会话。

在[下一课][next-lesson]中，你将把无障碍功能发布为拉取请求，并审查本实验中本地自定义智能体生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代优化 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
