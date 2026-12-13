<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>换个 AI，不用重新介绍自己。</strong></p>

Who-am-I 是你和不同 AI 共用的私人记忆库。你照常聊天，AI 帮你把近况、计划和待办整理成笔记。文件归你保管，随时能打开看，也能自己改。

周六请朋友来家里吃饭。你跟 ChatGPT 说过谁吃素、谁不吃辣，换到 Muse 问菜单，就不用再交代一遍了。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-01-cross-ai-dinner.gif">
  <img alt="ChatGPT 记下朋友的忌口。Muse 只听到「周六请客，做点什么菜好？」就推荐了菌菇豆腐煲和蒜蓉时蔬。" src="assets/demos/zh/01-cross-ai-dinner.gif">
</picture>

<a name="一句话开始"></a>

## 如何开始

不用安装 Who-am-I。把这段话发给[能读写文件或 GitHub 仓库的 AI](#哪些-ai-能用)。已经有记忆库，可以[直接接着用](#接入旧库)。

```text
请按这里的 AGENTS.md 帮我建个私人记忆库，叫 who-am-ai。
https://github.com/EricFeng9/Who-am-I-Public
先用两三句话说说存在哪儿、会记什么，等我确认。
建好后，给我一句带地址的话，让其他 AI 只读这份记忆库。
```

<a name="ai-让我自己建-github-仓库怎么办"></a>

只在电脑上用，选一个不共享的文件夹就行。手机和电脑都要用，推荐用自己的 GitHub 私有仓库。[新建仓库](https://github.com/new)时选 **Private**（私有）。上面的公开项目只放空白模板。

看完 AI 提议的保存位置和记录方式，觉得合适就回「可以，就按你说的办。」建好后，存下它发来的那句**带地址的话**。

<a name="ai-打不开链接怎么办"></a>

> **AI 打不开链接？** 在电脑上新建一个文件夹，用 AI 打开它。把[空白模板](https://github.com/EricFeng9/Who-am-I-Public/archive/refs/heads/main.zip)解压进去，将上面的网址换成「刚解压的文件夹」，再发一次。

<a name="换一个-ai-接着用"></a>

### 换个 AI 接着聊

拿开头的聚餐举个例子。先把朋友的忌口告诉第一个 AI，等它确认已经保存。

> 帮我记一下，周六有四个朋友来家里吃饭，一个吃素，一个不吃辣。

<a name="接入旧库"></a>

在另一个 AI 里打开**同一个文件夹**，或授权它读取你的私有仓库。把那句带地址的话发过去，接着问就行。

> 周六请客，做点什么菜好？

没存那句话，直接说「用我这份 Who-am-I，先只读」也行。想让它也帮你记，再给它写入权限。

不想每次都贴地址，可以问「下次开新对话也能找到这里吗？要改哪些设置，先给我看。」

<a name="日常怎么用"></a>

## 平时怎么用

**搬家还有什么没办？** 纸箱买好了，宽带也退了。告诉 Muse，它就能在 ChatGPT 记下的清单里划掉这两项。还剩一件，约搬家车。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-02-progress-moving.gif">
  <img alt="ChatGPT 记下三件搬家待办。Muse 听说纸箱已买、宽带已退，更新清单后只剩约搬家车。" src="assets/demos/zh/02-progress-moving.gif">
</picture>

**改主意了，自己改一行笔记。** 本来想送妈妈茶叶，AI 建议在贺卡上写「冬天泡杯热茶暖暖身」。打开笔记，把礼物改成运动鞋，再问同一句话，这次它写到了穿新鞋散步。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-03-edit-yourself-gift.gif">
  <img alt="我把 ChatGPT 记下的礼物从茶叶改成轻便运动鞋。新对话里没提礼物是什么，Muse 在贺卡里写到了穿新鞋散步。" src="assets/demos/zh/03-edit-yourself-gift.gif">
</picture>

## 哪些 AI 能用？

按我的账号和配置整理。✅ 能用　⚙️ 需要配置　❌ 不能用

| AI | 读记录 | 存记录 | GitHub 读写 | 日历 | 提醒 | 云盘 | 邮件 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT 网页版 | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ChatGPT（Codex）客户端 | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini 网页版（仅导入时的内容） | ⚙️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

<a name="需要日历邮件或网盘时"></a>

**基础功能**　AI 能读写你的文件，就能记近况、写日记、管待办、查改记录，换个 AI 也能接着用。

**扩展功能**　记下待办不会自动发通知。想让 AI 到点提醒你，还得接入日历或提醒工具。跨设备同步、存网盘、查邮件也需要额外权限。用到时，AI 会问你要不要连接相应的服务（连接器或 MCP）。

## 工作原理

**不同的 AI 通过同一份笔记接着聊。** 理解你的话、整理笔记、查找信息，都由你正在用的 AI 完成。Who-am-I 提供文件夹结构和读写规则，两个平台不用互传聊天记录。

### 私人库里有什么？

你可以把私人库放在自己的电脑、GitHub 私有仓库或 NAS 上。打开它，就能看到 AI 用的规则和它帮你整理的笔记。笔记是普通的 Markdown 文本，用记事本就能看、能改。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-architecture.svg">
  <img width="100%" src="assets/diagrams/architecture.svg" alt="ChatGPT 写入、你查看或修改、Muse 读取同一份私人库。库里有操作规则、查找目录、笔记原文、日记和附件。">
</picture>

接入时，AI 先读 `AGENTS.md`，了解哪些事可以直接做、哪些要先问你。遇到具体任务，再去 `rules/` 查相应的规则。

**每个 AI 能做什么，取决于你给它的权限。** 比如，你可以让 ChatGPT 读写，给 Muse 只读权限。这样 Muse 能用笔记推荐菜单，但不能替你改动清单。

只有你要求或同意，AI 才会添加待办或设置提醒。保存敏感信息、修改长期偏好或规则前，也要先问你。哪次不想留记录，直接说「这次别记进 Who-am-I」。

### 从「帮我记一下」到「周六做什么菜」

1. **先看有没有记过。** ChatGPT 按日期和主题查找这次聚餐的笔记。找到了就补充原文，没记过才在 `events/` 里新建一份。
2. **记清楚谁吃素。** 周六有四个朋友来吃饭，一位吃素，一位不吃辣。这些细节留在聚餐笔记里，避免把「朋友吃素」记成「你吃素」。
3. **在目录里留个链接。** ChatGPT 把「周六聚餐」加到经历目录，点开标题就能看到原文。写完后，它会重新打开文件核对，告诉你记了什么、存在哪儿。

你换到 Muse，问「周六请客，做点什么菜好？」Muse 从总目录 `INDEX.md` 进入「生活经历」，再点开「周六聚餐」。下图用 `dinner.md` 作为示例文件名。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-lookup.svg">
  <img width="100%" src="assets/diagrams/lookup.svg" alt="Muse 从 INDEX.md 找到经历目录 indexes/experiences.md，点开周六聚餐的链接，在 events/dinner.md 里核对朋友的忌口。">
</picture>

AI 只需查看相关笔记。已经知道文件在哪儿，就直接打开。没找到，会换个关键词或按日期再查一次。仍然无法确定时，它应该告诉你缺了什么。

想核对答案，可以直接问「你参考了哪条笔记？把原文给我看看。」

### 后来改了主意，另一个 AI 怎么知道？

**一件事只维护一份原文。** 每条记录都有固定的编号（`id`）和文件位置。目录和日记通过链接引用它，这样改一个地方就够了。

- **自己改笔记。** 你把送妈妈的礼物从茶叶改成运动鞋。保存后，Muse 下次读到这份笔记，就能按新礼物写贺卡。用 GitHub 时，本地改完还要同步到同一个私有仓库。
- **让 AI 更新待办。** 给 Muse 写入权限后，告诉它「纸箱买好了」。它会在原来的笔记里标记完成，把链接从待办清单移到当年的「已完成」清单。笔记还在，以后也查得到。

**两边同时改了怎么办？** AI 保存前会再读一遍最新版。如果一边把聚餐改到周五，另一边改到周日，又看不出哪天才对，AI 应该先问你，避免覆盖刚改好的内容。
