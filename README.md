# Adaptive Development Skills

一套面向 Codex 等编程代理的开发技能包。用户通常从一句话需求开始；技能帮助代理结合**当前事实与授权**选择下一步，并把补充信息聚焦在真正影响行动的决定上。

技能聚焦**模型容易判断错、且判断失误代价大**的经验：静态搜索需结合动态调用证据、外部行为以实际安装版本为准、正式环境数据源保持只读、评审保持独立、交付尊重用户当前任务的明确要求。通用开发方法论（怎么追调用方、怎么写测试、怎么做 spike、怎么读迁移指南）由代理已有能力承担。

## 安装

支持 standalone Skills、Codex Plugin、VS Code Copilot 插件三种安装方式。详见 [安装文档](docs/installation.md)。

## 技能目录

| 技能 | 用途 |
|---|---|
| [`requirements-discussion`](skills/requirements-discussion/SKILL.md) | 按需讨论待定需求与取舍，将共识交回现有流程 |
| [`software-development`](skills/software-development/SKILL.md) | 开始开发任务时使用，从实现功能、修复缺陷、重构代码到验证与交付，小改动也适用 |
| [`writing-style`](skills/writing-style/SKILL.md) | 为读者组织措辞：在对话中解释决定，编写可照做的技能指令与配套指南，或改写项目文本 |

## 其他思想来源

- [obra/superpowers](https://github.com/obra/superpowers)
- [lzj960515/codex-workbench](https://github.com/lzj960515/codex-workbench)（项目文本写作参考：[`plain-writing`](https://github.com/lzj960515/codex-workbench/blob/main/skills/plain-writing/SKILL.md)）
- [lzj960515/codrive](https://github.com/lzj960515/codrive)
- [Claude Code Worktrees](https://code.claude.com/docs/en/worktrees)
