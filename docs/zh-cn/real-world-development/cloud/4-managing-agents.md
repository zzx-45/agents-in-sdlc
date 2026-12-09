---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体分别处理了三项改进用户体验和添加功能的任务。云智能体虽然能够异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，你可以查看所有创建了未关闭拉取请求（PR）的智能体任务，了解已执行的操作，还可以引导正在运行的会话。

本课将学习如何：

- 使用智能体页面监控云智能体任务。
- 引导正在运行的会话，请求添加其他功能。

## 场景

团队要求添加高对比度模式后，意识到也可以同时添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，顺便实现浅色模式也很合理。现在，你要引导智能体，同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 前往 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该会看到之前分配给 Copilot 的任务，包括：
    - 为代码库补充文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作。可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成指定任务所需的各种步骤。

> [!NOTE]
> 具体显示的步骤取决于 Copilot 的工作进度和采用的方法。

4. 另外，查看右侧显示的拉取请求（PR）面板。你可以在此查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

查看当前运行的任务后，现在让我们在智能体处理高对比度模式的同时，要求它添加浅色模式切换功能。

1. 选择负责添加高对比度模式的会话。会话标题取决于 Copilot 使用的名称和当前工作状态。

    ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。此时你会看到类似以下内容的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务，以及用于在 Copilot 工作期间引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其加入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会开始处理更新后的任务！它会在完成你发送消息时正在执行的具体步骤后，将新请求加入工作流程。

这同样需要几分钟。等待时，可以回顾并思考目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心控制台。你可以用它跟踪所有正在运行和已完成的任务、审查智能体执行的工作，还可以调整正在运行的任务范围或补充指导。

你探索了以下内容：

- 使用控制中心和智能体页面监控云智能体任务。
- 引导正在运行的会话，请求添加其他功能。

Copilot 正在完成功能实现。接下来，我们将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
