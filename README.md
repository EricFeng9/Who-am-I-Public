<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>
<p align="center"><strong>换个Personal Agent，不用重新介绍自己。</strong></p>

你有哪些偏好、最近在忙什么、手头的事办到了哪一步，都是 Personal Agent 理解你时用得上的背景。**这份个人上下文，应该由你自己保管。**

本框架可以让你用最低的成本搭建并维护自己的个人上下文仓库，让不同的 Agent 共用一份个人上下文。搭建并接入本框架到任意一个Agent后，其会在聊天过程中把值得记住的事整理成笔记，把针对你的个人记忆写入到同一个上下文仓库中，让不同的Agent都认识同一个你。

[快速开始](#快速开始) · [接入已有的库](#接入已有的记忆库) · [支持的 AI](#支持的-ai-和功能) · [工作原理](#工作原理) · [隐私与权限](#隐私与权限) · [升级个人库](#升级个人库) · [使用帮助](#使用帮助)

<a name="日常怎么用"></a>
<a name="平时怎么用"></a>
<a name="平时能帮你做什么"></a>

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

<p align="center">⭐ 如果 Who-am-I 对你有帮助，欢迎在<a href="https://github.com/EricFeng9/Who-am-I-Public">项目首页</a>点个 <strong>Star</strong>。</p>

<a name="一句话开始"></a>
<a name="如何开始"></a>

## 快速开始

**第一次用**，把这段话发给[能读写文件或 GitHub 仓库的 Agent](#支持的-ai-和功能)。已经有仓库，可以[直接接入](#接入已有的个人上下文仓库)。

```text
请按这里的 AGENTS.md 帮我建好我的个人上下文仓库，叫 who-am-ai。
https://github.com/EricFeng9/Who-am-I-Public
建好后，请引导我设置长期指令，让新对话也能自动找到这个仓库。
```

Agent 会引导你搭建自己的个人上下文仓库。

- **只在自己的电脑上用**，就说「单独建个文件夹，放在我电脑上」。
- **手机和电脑都要用**，推荐用自己的 GitHub **私有仓库**。

<a name="接入旧库"></a>
<a name="换一个-ai-接着用"></a>
<a name="换个-ai-接着聊"></a>
<a name="接入已有的记忆库"></a>

### 接入已有的个人上下文仓库

**换一个 Agent 时**，把下面这段话和你自己的仓库地址发给它。

```text
请按仓库里的 AGENTS.md 帮我接入已有的 Who-am-I 个人上下文仓库。
<你的私有仓库地址或本地文件夹路径>
请引导我设置长期指令，让新对话也能自动找到这个仓库。
```

<a name="让新对话自动找到私人库"></a>
<a name="每次开新对话都要贴地址吗"></a>

### 让新对话自动找到仓库

新建或接入仓库后，Agent 会把你的私人仓库地址填进下面这行提示词。

```text
我的 Who-am-I 仓库在 <私人仓库地址或路径>。涉及我的个人情况时，按库内 AGENTS.md 和 INDEX.md 查阅原文，在授权范围内维护记录，每次更新都告诉我。
```

根据平台不同，这行提示词可以放在**自定义指令、System Prompt 或工作区规则**里。Agent 能代填时，会在你确认后帮你加好。需要手动添加时，它会告诉你把哪一行贴到哪里。

### 记下第一件事

设置好后，像平时一样和 Agent 聊天就行。

> 周六有四个朋友来家里吃饭，一个吃素，一个不吃辣。我六点才能到家，七点能开饭吗？

Agent 帮你安排做饭的时间，也会顺手记下人数和忌口，告诉你记在了哪里。

**新开一段对话**，这次不用贴仓库地址，直接问它。

> 周六的晚饭要准备几人份？买菜有什么要注意的？

加上你自己，一共五人份，一位朋友吃素，一位不吃辣。换成接入同一仓库的另一个 Agent，也能接着聊。

<a name="哪些-ai-能用"></a>

## 支持的 AI 和功能

**基础功能**只需要 Agent 能读写文件。记录近况、整理个人档案、写日记、管理待办，都可以直接在仓库里完成。

<a name="需要日历邮件或网盘时"></a>

**扩展功能**取决于你用的 Agent。比如你想让它把聚餐加到日历，提前提醒你买菜，直接跟它说就行。需要接入日历、云盘或邮箱时，Agent 会引导你配置相应的连接器或 MCP。

下面是我用自己的账号试过的几个 Agent。✅ 能用　⚙️ 需要配置　❌ 不能用

| AI | 读记录 | 存记录 | GitHub 读写 | 日历 | 提醒 | 云盘 | 邮件 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT 网页版 | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| ChatGPT（Codex）客户端 | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini 网页版（仅导入时的内容） | ✅ | ✅ | ❌ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |

## 工作原理

<a name="私人库里有什么"></a>
<a name="私人库的文件结构"></a>

### 个人上下文仓库

光是周六吃什么、提前准备些什么，你就能聊上半个小时。换个 Agent 时，需要带过去的个人上下文可能就这么一行。

> 周六在家请客，加上自己一共五个人。一位朋友吃素，一位不吃辣。六点到家，想在七点开饭。

**你用的 Agent 负责从聊天中整理出这些信息，Who-am-I 提供一套通用的文件结构和读写规则。** 一个 Agent 写下来的记录，另一个 Agent 也知道去哪里找、该怎么更新。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-architecture.svg">
  <img width="100%" src="assets/diagrams/architecture.svg" alt="两个 Agent 读写同一份个人上下文仓库，你也可以直接查看和修改。库里有操作规则、查找目录、元事件、日记和附件。">
</picture>

仓库里的笔记都是 Markdown 文件，用记事本就能打开。你可以直接改，也可以交给 Agent 维护。接入时，Agent 会先读 `AGENTS.md` 了解你的要求，具体操作按 `rules/` 里的规则执行。

<a name="元事件怎么把几次对话连起来"></a>
<a name="什么是元事件"></a>

### 元事件

今天你把「约搬家车」加到待办里，明天你说「已经下单了」，后天又说「司机接单了」。即使三次聊天用的是三个不同的 Agent，说的也都是同一件事。

**一件事只保留一份原始记录，有了新进展就接着更新。我们把这份记录叫作「元事件」。**

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-meta-event.svg">
  <img width="100%" src="assets/diagrams/meta-event.svg" alt="搬家计划、待办清单和当天的日记都指向 events/moving-truck.md。约车的编号是 moving-truck，类型是 task，已下单但还在等司机确认，状态为 waiting。">
</picture>

搬家计划、待办清单和当天的日记里都可以提到「约搬家车」。这三处都链接到同一份 `events/moving-truck.md`。司机接单后，更新这一份记录，其他 Agent 从这三处都能查到最新进展。

买纸箱、退宽带和约搬家车可以分别办完，所以各自对应一个元事件，有各自的编号（`id`）。你的经历、决定、项目和个人档案也都可以用元事件来组织。

<a name="待办什么时候才算办完"></a>
<a name="待办的状态变化"></a>

### 从记录到待办

你说「月底要搬家」，Agent 会把它记作近况。你让它跟进哪件事，它就把哪件事加到待办里。Agent 觉得有必要跟进时，也会主动问你。

| 你和 Agent 说的话 | 约车的进展 | 在哪里看 |
| --- | --- | --- |
| 帮我跟进一下约车的事。 | 待办 `pending` | Todo |
| 下单了，还在等司机接单。 | 等待结果 `waiting` | Todo |
| 司机接单了，车约好了。 | 已完成 `completed` | Done |

Todo 和 Done 里放的都是指向元事件的链接。事情办完了，链接从待办移到当年的完结清单，之前的过程也都还在。

<a name="从帮我记一下到周六做什么菜"></a>
<a name="换个-ai怎么找到上次聊的事"></a>

### 按索引查找原文

即使仓库里积累了几千条记录，Agent 也只需要读和这次对话有关的几条。比如你问「周六做什么菜」，Agent 会从总目录 `INDEX.md` 找到经历索引，点开「朋友聚餐」这条记录，查看之前记下的安排。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-lookup.svg">
  <img width="100%" src="assets/diagrams/lookup.svg" alt="Agent 从 INDEX.md 找到经历索引 indexes/experiences.md，点开朋友聚餐的链接，在 events/dinner.md 里核对朋友的忌口。">
</picture>

同样，问「搬家还有什么没办」，Agent 就去查待办。问「搬家那天心情怎么样」，它就去翻那天的日记。**索引告诉 Agent 去哪里找，具体内容以原文为准。**

<a name="后来改了主意另一个-ai-怎么知道"></a>
<a name="你改过的笔记另一个-ai-什么时候能看到"></a>

### 手动修改与同步

你可以直接打开妈妈生日那条笔记，把「送茶叶」改成「送一双轻便的运动鞋」。改完这一次，所有接入仓库的 Agent 下次读到的都是你改过的内容。

在自己的电脑上，几个 Agent 可以直接读写同一个文件夹。跨设备使用时，把修改同步到同一个 GitHub 私有仓库或自己的 NAS 就可以了。

## 隐私与权限

**你的个人上下文仓库由你自己保管。** 你可以让几个 Agent 共同维护，也可以让其中某个 Agent 只读。授权后，相应的平台可以处理 Agent 读取到的内容。

你也可以直接跟 Agent 说「这次聊天别记进仓库」，或者「以后写日记前先问我」。保存敏感信息、修改长期偏好或工作规则之前，Agent 会先征求你的意见。

<a name="先检查版本"></a>
<a name="看过改动再确认"></a>

## 升级个人库

框架发布新版本后，把这段话发给任意一个能读写仓库的 Agent。几个 Agent 共用同一个仓库，升级一次就够了。

```text
请按这里的 rules/upgrade.md 把我的个人上下文仓库升级到最新版。
https://github.com/EricFeng9/Who-am-I-Public
```

Agent 会先告诉你有哪些改动，你确认后它会完成备份和升级，保留你的个人记录和自定义规则。

<a name="常见问题"></a>

## 使用帮助

<a name="为什么记了待办还要单独设置提醒"></a>
<a name="设置和关闭提醒"></a>

| 你想做的事 | 可以直接跟 Agent 说 |
| --- | --- |
| 整理第一份个人档案 | 根据我们之前聊过的内容，帮我整理一份个人档案，先给我看看。 |
| 回顾最近的生活 | 翻翻这个月的日记，我最近都在忙些什么？ |
| 设置提醒 | 周六下午五点提醒我买菜。 |
| 取消提醒 | 菜已经买好了，帮我把提醒关了。 |

<a name="ai-打不开链接怎么办"></a>
<a name="ai-打不开公开模板的链接怎么办"></a>
<a name="用本地模板开始"></a>
<a name="ai-让我自己建-github-仓库怎么办"></a>
<a name="手动创建-github-私有仓库"></a>

[下载空白模板](https://github.com/EricFeng9/Who-am-I-Public/archive/refs/heads/main.zip) · [新建 GitHub 私有仓库](https://github.com/new)
