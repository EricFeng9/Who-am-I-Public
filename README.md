<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="#快速开始">快速开始</a> · <a href="#升级个人库">升级个人库</a></p>
<p align="center"><strong>换个Personal Agent，不用重新介绍自己。</strong></p>

你有哪些偏好、最近在忙什么、手头的事办到了哪一步，都是 Personal Agent 理解你时用得上的背景。**这份个人上下文，应该由你自己保管。**

本框架可以让你用最低的成本搭建并维护自己的个人上下文仓库，让不同的 Agent 共用一份个人上下文。搭建并接入本框架到任意一个Agent后，其会在聊天过程中把值得记住的事整理成笔记，把针对你的个人记忆写入到同一个上下文仓库中，让不同的Agent都认识同一个你。

## 日常使用

### 场景1: 换个 Agent，也能接着聊

周六来吃饭的朋友里，一位吃素，一位不吃辣。你在一个 Agent 里提过这件事，换个 Agent 直接问「周六请客，做点什么菜好？」它就能照顾到两位朋友的忌口。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-01-cross-ai-dinner.gif">
  <img alt="第一个 Agent 记下朋友的忌口。另一个 Agent 读到聚餐安排，推荐了菌菇豆腐煲和蒜蓉时蔬。" src="assets/demos/zh/01-cross-ai-dinner.gif">
</picture>

### 场景2:事情有进展，待办跟着更新

你让 Agent 列好搬家清单。过了几天，你跟另一个 Agent 说「纸箱买好了，宽带也退了」。它在同一张清单上划掉两项，只剩下约搬家车。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-02-progress-moving.gif">
  <img alt="搬家清单上的三件事办完了两件，换个 Agent 也能接着更新进度。" src="assets/demos/zh/02-progress-moving.gif">
</picture>

### 场景3:改了主意，自己改一行笔记

你打开笔记，把送妈妈的生日礼物从茶叶改成运动鞋。下次请 Agent 写贺卡，你没提买了什么，它却写到了穿上新鞋去散步。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-03-edit-yourself-gift.gif">
  <img alt="你把笔记里的茶叶改成了轻便运动鞋。新对话里，Agent 在贺卡中写到了穿新鞋散步。" src="assets/demos/zh/03-edit-yourself-gift.gif">
</picture>

<p align="center">⭐ 如果 Who-am-I 对你有帮助，欢迎给这个项目点个 <strong>Star</strong>。</p>

## 快速开始

### 1、初始化仓库

把下面这段话发给能读写文件或 GitHub 仓库的 Agent。

```text
请按这里的 AGENTS.md 帮我建好我的个人上下文仓库，叫 who-am-ai。
https://github.com/EricFeng9/Who-am-I-Public
```

推荐创建一个自己的 GitHub **私有仓库** 来作为个人上下文仓库，方便跨设备、跨 Agent 访问。建好后，Agent 会把仓库地址或文件夹路径发给你。

### 2、接入 Agent

**刚建好仓库**，跟着当前 Agent 的提示继续设置就行。

**换一个 Agent**，在下面填上你自己的仓库地址或文件夹路径，再把这段话发给它。

```text
请按仓库里的 AGENTS.md 帮我接入已有的 Who-am-I 个人上下文仓库。
<你的私有仓库地址或本地文件夹路径>
请引导我设置长期指令，让新对话也能自动找到这个仓库。
```

Agent 会引导你把下面这行加到**自定义指令、System Prompt 或工作区规则**里，让新对话也能找到仓库。它能帮你填时，会先征得你的同意。手动添加时，把 `<私人仓库地址或路径>` 换成自己的地址或路径。

```text
我的 Who-am-I 仓库在 <私人仓库地址或路径>。涉及我的个人情况时，按库内 AGENTS.md 和 INDEX.md 查阅原文，在授权范围内维护记录，每次更新都告诉我。
```

### 3、尝试记录第一件事

告诉 Agent 一件你想让它记住的事。它会告诉你记了什么、存在哪里。

新开一段对话，或者换一个接入同一仓库的 Agent，直接问起这件事，看看它能不能接着聊。

## 支持的 AI 和功能

**基础功能**只需要 Agent 能读写文件。记录近况、整理个人档案、写日记、管理待办，都可以直接在仓库里完成。（推荐放在自己的 GitHub 私有仓库中使用）

**扩展功能**取决于你用的 Agent 及接入的外部工具。比如你想让它把聚餐加到日历里，Agent 就需要连接相应的日历应用（如 Google Calendar）。

下面是作者试过的几个 Agent。✅ 能用　⚙️ 需要配置　❌ 不能用

| AI | 读记录 | 存记录 | GitHub 读写 | 日历 | 提醒 | 云盘 | 邮件 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT 网页版 | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| ChatGPT（Codex）客户端 | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini 网页版（仅导入时的内容） | ✅ | ✅ | ❌ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |

## 工作原理

### 个人上下文仓库

光是周六吃什么、提前准备些什么，你就能聊上半个小时。换个 Agent 时，需要带过去的个人上下文可能就这么一行。

> 周六在家请客，加上自己一共五个人。一位朋友吃素，一位不吃辣。六点到家，想在七点开饭。

**你用的 Agent 负责从聊天中整理出这些信息，Who-am-I 提供一套通用的文件结构和读写规则。** 一个 Agent 写下来的记录，另一个 Agent 也知道去哪里找、该怎么更新。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-architecture.svg">
  <img width="100%" src="assets/diagrams/architecture.svg" alt="两个 Agent 读写同一份个人上下文仓库，你也可以直接查看和修改。库里有操作规则、查找目录、元事件、日记和附件。">
</picture>

仓库里的笔记都是 Markdown 文件，用记事本就能打开。你可以直接改，也可以交给 Agent 维护。接入时，Agent 会先读 `AGENTS.md` 了解你的要求，具体操作按 `rules/` 里的规则执行。

### 元事件

今天你把「约搬家车」加到待办里，明天你说搬家车下单了，后天又说司机接单了。即使三次聊天用的是三个不同的 Agent，说的也都是同一件事。

**一件事只保留一份原始记录，有了新进展就接着更新。我们把这份记录叫作「元事件」。**

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-meta-event.svg">
  <img width="100%" src="assets/diagrams/meta-event.svg" alt="搬家计划、待办清单和当天的日记都指向 events/moving-truck.md。约车的编号是 moving-truck，类型是 task，已下单但还在等司机确认，状态为 waiting。">
</picture>

搬家计划、待办清单和当天的日记里都可以提到「约搬家车」。这三处都链接到同一份 `events/moving-truck.md`。司机接单后，更新这一份记录，其他 Agent 从这三处都能查到最新进展。

买纸箱、退宽带和约搬家车可以分别办完，所以各自对应一个元事件，有各自的编号（`id`）。你的经历、决定、项目和个人档案也都可以用元事件来组织。

### 从记录到待办

你说「月底要搬家」，Agent 会把它记作近况。你让它跟进哪件事，它就把哪件事加到待办里。Agent 觉得有必要跟进时，也会主动问你。

| 你和 Agent 说的话 | 约车的进展 | 在哪里看 |
| --- | --- | --- |
| 帮我把约搬家车单独加到待办里。 | 待办 `pending` | Todo |
| 搬家车下单了，还在等司机接单。 | 等待结果 `waiting` | Todo |
| 司机接单了，车约好了。 | 已完成 `completed` | Done |

Todo 和 Done 里放的都是指向元事件的链接。事情办完了，链接从待办移到当年的完结清单，之前的过程也都还在。

### 按索引查找原文

即使仓库里积累了几千条记录，Agent 也只需要读和这次对话有关的几条。比如你问「周六做什么菜」，Agent 会从总目录 `INDEX.md` 找到经历索引，点开「朋友聚餐」这条记录，查看之前记下的安排。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-lookup.svg">
  <img width="100%" src="assets/diagrams/lookup.svg" alt="Agent 从 INDEX.md 找到经历索引 indexes/experiences.md，点开朋友聚餐的链接，在 events/dinner.md 里核对朋友的忌口。">
</picture>

同样，问「搬家还有什么没办」，Agent 就去查待办。问「搬家那天心情怎么样」，它就去翻那天的日记。**索引告诉 Agent 去哪里找，具体内容以原文为准。**

### 手动修改与同步

你可以直接打开妈妈生日那条笔记，把「送茶叶」改成「送一双轻便的运动鞋」。改完这一次，所有接入仓库的 Agent 下次读到的都是你改过的内容。

在自己的电脑上，几个 Agent 可以直接读写同一个文件夹。跨设备使用时，把修改同步到同一个 GitHub 私有仓库或自己的 NAS 就可以了。

## 隐私与权限

**你的个人上下文仓库由你自己保管。** 你可以让几个 Agent 共同维护，也可以让其中某个 Agent 只读。授权后，相应的平台可以处理 Agent 读取到的内容。

你也可以直接跟 Agent 说「这次聊天别记进仓库」，或者「以后写日记前先问我」。保存敏感信息、修改长期偏好或工作规则之前，Agent 会先征求你的意见。

## 升级个人库

框架发布新版本后，把这段话发给任意一个能读写仓库的 Agent。几个 Agent 共用同一个仓库，升级一次就够了。

```text
请按这里的 rules/upgrade.md 把我的个人上下文仓库升级到最新版。
https://github.com/EricFeng9/Who-am-I-Public
```

Agent 会先告诉你有哪些改动，你确认后它会完成备份和升级，保留你的个人记录和自定义规则。

## 使用帮助

| 你想做的事 | 可以直接跟 Agent 说 |
| --- | --- |
| 整理第一份个人档案 | 只用我说过的信息整理一份个人档案，先给我看看。 |
| 回顾最近的生活 | 翻翻这个月的日记，我最近都在忙些什么？ |
| 设置提醒 | 周六下午五点提醒我买菜。 |
| 取消提醒 | 菜已经买好了，帮我把提醒关了。 |

## Q&A

以 ChatGPT 为例，点左侧的 **Plugins（插件）**，在 **Search plugins** 里搜你想用的服务。用哪个就连哪个。

<picture>
  <source media="(max-width: 680px)" srcset="assets/faq/small-chatgpt-plugins.png">
  <img width="100%" src="assets/faq/chatgpt-plugins.png" alt="ChatGPT 左侧的 Plugins 入口，以及插件列表里的 1 GitHub、2 Gmail、3 Google Calendar。">
</picture>

第一次用，点插件旁的 **＋** 或详情页里的 **Install plugin**，按提示点 **Connect**，登录并授权。像图里这样显示 **…** 时，点开插件详情，看看连的是哪个账号。

**1. 怎么接入 GitHub？**

选 **GitHub**，在 GitHub 授权页只勾选你自己的私有仓库，默认叫 `who-am-ai`。还没建库的话，先按「快速开始」第 1 步建好，再回到插件的仓库设置里勾选它。

回到 ChatGPT，发下面这句话。仓库改过名的话，换成你自己的仓库名。

```text
请打开我的 GitHub 私有仓库 who-am-ai 里的 VERSION 文件。
告诉我版本号，并附上文件链接。
```

点开链接，核对仓库名和版本号。如果当前对话只能读，保存新记录时可以用有写入权限的 Codex。

**2. 怎么接入邮箱？**

用 Gmail 就选 **Gmail**，登录你平时收邮件的 Google 账号。用 Outlook 就选 **Outlook Email**。

连好后，挑一封你知道已经收到的邮件试试。把下面的「面试」换成邮件标题里的关键词。

```text
帮我找最近一封标题里有「面试」的邮件，只告诉我发件人和日期。
```

**3. 怎么接入日历？**

选 **Google Calendar**，登录手机上用的 Google 账号。回到已经接入 Who-am-I 的对话，选一个日历来存放日程。

```text
请列出我能添加日程的 Google 日历，让我选一个作为 Who-am-I 的主日历。
以后只同步我明确说要加到日历里的安排。
```

选好并确认后，下次有安排就直接说「把明天下午 3 点到 4 点的组会加到日历里」。打开手机日历，看看对应时间有没有这场组会。

**安卓手机**可以直接用 Google 日历。手机上没看到日程时，先确认登录的是同一个账号，再点左上角的 **☰**，勾选刚才选的日历。
