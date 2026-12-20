---
id: logs
title: "Logs"
sidebar_label: "Logs"
sidebar_position: 8
description: "Find the execution logs of your tasks by date, machine, workflow or level, and export them."
displayed_sidebar: cloudSidebar
---

# Logs

The **Logs** tab lists the log messages that your automations write when they run. Use it to investigate a task, for example to find the error that stopped a run.

## Find logs

1. In **Automation**, click the **Logs** tab ①.
2. Select the date range ②.
3. Narrow the list with the filters ③.

   | Filter | Description |
   | --- | --- |
   | **Search** | Finds log entries by text. |
   | **Select Machine...** | Shows only the logs of the selected machine. |
   | **Select Workflow...** | Shows only the logs of the selected workflow. |
   | **Select Level...** | Shows only the logs of the selected severity level. |

   ![Logs tab: Logs tab, date range, filters and Export log button](/static/img/cloud/user-guide/3-8-logs.webp)

The list shows the following information for each log entry:

| Column | Description |
| --- | --- |
| Time Stamp | The exact time when the action ran. |
| Level | The severity at which the message was logged. Center uses these levels: OFF, FATAL, ERROR, WARNING, INFORMATION, DEBUG and VERBOSE. |
| Agent Name | The agent that wrote the message. |
| Workflow Name | The workflow that the message belongs to. |
| Version | The version of the package. |
| Task Id | The task that the message belongs to. |
| Message | The logged message. It can also be a message that you log with the **Log Message** activity in Akabot Studio. |

## Export logs

1. Set the date range ② and the filters ③ for the logs that you need.
2. Click **Export log** ④.

You can export all logs or only the filtered logs. **Export log** is available only when the list has data.

## Related topics

- [Tasks](./tasks.md)
- [Workflows](./workflows.md)
