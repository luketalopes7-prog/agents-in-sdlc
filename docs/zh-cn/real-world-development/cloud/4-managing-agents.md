---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot 云智能体处理了三个旨在改善用户体验和添加功能的独立任务。云智能体虽然能够异步自主工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制面板中，你可以查看所有拥有未关闭拉取请求（PR）的智能体任务，检查已执行的操作，甚至可以指导正在进行的会话。

本课将学习如何：

- 使用智能体页面监控云智能体任务。
- 指导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到也可以同时添加浅色模式。由于网站样式和切换功能都在修改中，因此一并加入浅色模式很合理。现在，你将指导智能体的工作，确保它同时添加浅色和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从仓库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和执行方式而有所不同。

4. 另请注意右侧显示的拉取请求（PR）面板。你可以通过该面板查看 PR 和已更改的文件，以便进一步监控。

## 指导云智能体

现在已经查看正在执行的任务，接下来让 Copilot 在实现高对比度模式的同时，也添加浅色模式切换功能。

1. 选择涉及添加高对比度模式的会话。具体标题取决于 Copilot 使用的名称和当前工作状态。

    ![智能体控制面板中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。此时，你会开始看到类似下面的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务，其中突出显示了 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，Copilot 正在执行的步骤完成后，就会把新要求纳入工作流程。

这可能还需要几分钟，正好可以暂停一下，回顾至今学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，它是监控和指导 GitHub Copilot 云智能体任务的中心位置。在这个控制面板中，你可以跟踪所有正在进行和已完成的任务、审查已执行的工作，甚至可以重定向正在运行的任务以调整范围或补充指导。

本课探索了以下内容：

- 使用控制面板和智能体页面监控云智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来，你将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
