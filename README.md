# Who-am-I

**简体中文** | [English](README.en.md)

**Agent-first Personal Context Repository** · 面向 AI Agent 的个人上下文空白框架。

```mermaid
flowchart TD
    U[用户] --> A[任意 AI Agent]
    A <--> E[events/ 唯一元事件]
    E --- I[主题索引、Todo、Done]
    J[journal/ 每日日记] --> E
    E --- F[原始附件或 Drive 引用]
    A -->|授权日历 MCP| C[指定主提醒日历]
    E --> C
    C --> N[日程与提醒]
    C -->|回读核验| A
```

核心功能使用普通 Markdown、相对链接及 Git，由 Agent 在授权范围内按需检索、维护与核验。无需数据库、Embedding、专用程序或后台服务。

## 一句话部署

向具备文件或 GitHub 操作能力的 AI Agent 发送：

```text
请阅读 https://github.com/EricFeng9/Who-am-I-Public 的 README.md，按照部署流程建立并配置我的独立私人个人上下文仓库。自动完成已授权的步骤，指导我进行必要的操作与授权；首次使用时提醒我指定一个主提醒日历，完成后提供跨平台长期指令。
```

## 部署流程

1. 读取本 README、[AGENTS.md](AGENTS.md) 与 [INDEX.md](INDEX.md)，确认目标 GitHub 账户、仓库名称及本地路径。新建独立 Private 仓库或受控本地目录。可以使用 GitHub Template（如可用），或下载、clone 后复制空白框架；公开 Fork 只用于贡献通用框架。核对 remote、权限与可见性，未确认私人存储位置前禁止写入私人信息。
2. 授权需要访问仓库的 Agent 使用 GitHub 或本地文件。
3. 在授权范围内确认语言、时区、基本背景与维护要求，填写 [个人资料](events/profile.md)，用户可跳过任何非必要信息；按 [INDEX.md](INDEX.md) 整理明确授权导入的元事件。
4. 首次使用时明确指定唯一的主提醒日历（提供商、账户、Calendar ID），由 Agent 保存至 [日历设置](events/personal/calendar-settings.md) 并核对连接和读写、提醒权限。若尚未指定，Agent 必须提示用户选择；在确认前提醒功能保持未启用，其余功能正常使用。
5. 在各 Agent 平台配置下方长期指令。核验读取入口、相对链接、写入授权、目标可见性及经授权写入的记录；提供仓库地址、长期指令、已完成事项及需要用户完成的授权步骤。符合条件且获授权的功能默认启用，可以明确要求临时或长期关闭。

## 三类个人 Markdown 文件

| 路径 | 内容 |
| --- | --- |
| [events/](events/) | 元事件：个人背景、人物、经历、项目、决定、知识、事务及来源 |
| [journal/](journal/) | 每日独有的感受与表达，引用有关元事件 |
| [indexes/](indexes/) 和 [INDEX.md](INDEX.md) | 主题及状态索引，仅保存检索信息和引用 |
| [documents/](documents/) | 原始附件，来源与文件引用见元事件 |
| [AGENTS.md](AGENTS.md) | 全部操作、隐私及同步规范 |

元事件具有稳定 ID 和文件路径。每件事务在整个生命周期内维护同一个文件；其他元事件、日记及索引通过引用关联。索引不独立保存时间、状态、进度或结果。普通个人知识记录可以没有事务状态。

## Todo / Done 与元事件

```mermaid
flowchart LR
    E[唯一元事件] --> T[Todo 索引]
    T -->|核实完成、取消或终止| D[Done 索引]
    D -->|同一事务重新开展| T
    T -->|依据状态与日程同步| C[指定日历]
    D -->|关闭未来提醒| C
```

未完结事务状态包括 pending、scheduled、in_progress、waiting、recurring；完结状态包括 completed、cancelled、terminated。受跟踪事件只能属于 Todo 或 Done 之一。提交材料、付款等中间步骤完成后仍需等待结果的事务保留 Todo。状态变化时更新原元事件及索引，不移动原文件。

元事件使用 YAML Frontmatter 的 id、type、status（若适用）、schedule（日程、截止或提醒）及 calendar（绑定与同步状态）。Markdown 正文记录来源、背景、进展、结果及关联事件。字段定义与同步流程见 AGENTS.md。

## 日记与主动跟进

每天一份 `journal/YYYY/MM/YYYY-MM-DD.md`，保留独有感受、想法及有价值的日常交流。已独立管理的事实与事务使用链接；发现需要独立跟踪的事项时创建元事件。Agent 在当前交互中适时核实等待结果和未完成事项。用户询问日程、待办时，只以 Todo、Done 和对应元事件为权威来源。

## 日历与提醒

- 主提醒日历由用户明确选择；其他日历只用于授权的显示及冲突检查。同一提醒只能由指定主日历发送。
- 日期明确的日程和提醒通过授权日历 MCP 同步，具体活动占用时间，截止与普通提醒不占用时间。更新同一绑定，保留时区和周期例外。
- 事务完成、取消或终止时关闭未来提醒。Git 与日历独立写入，记录 pending、synced 或 failed，读回确认并在后续交互中核实尚未完成的同步。
- 禁止用 Agent Automation、Scheduled Task、Cron 或 Harness 定时任务维护 Who-am-I 个人事务提醒。日历未指定、权限不足或 MCP 不可用时，保留提醒需求并说明未启用或未同步。
- 普通日历通知无法自动运行 Agent 或判断条件；通过日历提醒用户核查，Agent 在后续互动中跟进。

## MCP 与原始文件

GitHub 或本地文件提供核心记录读写。Agent 自动发现相关 MCP 并核实权限；Google Drive 与日历 MCP 相互独立。原始文件默认以单文件 10 MB 为分界：小型文件优先存放于私人仓库 documents/，大型文件优先存于私人 Google Drive；对应元事件保存名称、来源、大小、File ID 及链接。大型文件归档需要仓库写入与 Drive 权限，写入后核验内容和访问权限。

## 跨平台长期指令

将 YOUR_GITHUB_OWNER/YOUR_PRIVATE_REPOSITORY 替换为实际私人仓库地址或本地目录，再配置至各 Agent 平台：

```text
我的个人上下文、长期记忆及个人事务记录保存在私有 GitHub 仓库 YOUR_GITHUB_OWNER/YOUR_PRIVATE_REPOSITORY 中，也可能提供该仓库的本地副本。
涉及我的个人情况、经历、项目、计划、关系、决策或事务时，读取根目录 AGENTS.md，并通过 INDEX.md 按需获取相关元事件和日记。
在授权范围内主动记录、更新、整理及核验，适时跟进 indexes/todo.md 所引用的事务。日程和待办以 Todo、Done 及对应元事件为唯一权威来源；提醒仅通过本人明确指定的主提醒日历 MCP 创建。首次使用未指定主提醒日历时提醒本人选择，确认前不启用提醒功能。
普通通用问题无需访问个人记录；无法访问仓库或 MCP 时说明限制，不猜测个人事实，不声称已保存或同步未核验的内容。遵守隐私规则和本人明确提出的功能关闭要求。
```

ChatGPT 等支持 GitHub 的平台通过连接器授权仓库；Codex、Claude Code、Cursor、Gemini CLI、Antigravity 等本地 Agent 可读取本地目录。实际能力依各平台权限而定。

## 框架更新与迁移

Agent 获取最新公开框架，先确认私人仓库与当前版本，保留本人资料、授权、定制规则及原始附件。对旧版个人记录逐项确定唯一元事件及稳定路径；合并重复权威信息，按状态建立互斥 Todo/Done 引用，迁移日记及主题索引并更新链接。检查所有元事件 ID、状态、引用、附件内容及权限，核验提交后再移除旧入口。已绑定的日历事件继续使用原 ID；未指定主提醒日历时询问用户，在确认前不创建通知。迁移有效的 Agent 提醒时先核验主提醒日历通知，再停用原任务。不能访问的外部提醒、未核验的记录与同步失败须明确报告。空白模板不能覆盖已有个人资料。

## 隐私与控制

个人资料仅保存至本人控制的私人仓库或受控本地目录。涉及密码、密钥、身份证件、银行卡、精确住宅地址及他人受保护信息等，遵守 AGENTS.md 的二次确认规则。公开框架仅保留空白模板。Git 历史与其他副本可能仍保存历史数据；临时检查产物使用受忽略规则管理的 .local/。
