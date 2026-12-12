<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>One identity. Any agent.</strong><br><a href="README.md">简体中文</a> · English</p>

## What is Who-am-I?

**Switch assistants without introducing yourself again.** Who-am-I is a template for a private folder of notes about you. Your AI can keep track of your experiences, preferences and plans there. You can open the files, correct them yourself and let another AI read the same notes.

There's no Who-am-I app to install. Start with an assistant that can read and write your files. You choose who gets access, what to follow up on and when to say “Don't save this.”

[See it in action](#see-it-in-action) · [Get started](#get-started) · [5 assistant setups](#which-assistants-work) · [5 everyday uses](#everyday-uses) · [5 optional connections](#optional-connections) · [How it works](#how-it-works)

## See it in action

### Does another assistant know my cat's name?

Tell Antigravity that you named your orange kitten Niangao. Give Codex access to the same notes and ask in a new chat, “What's my cat's name again?”

![Antigravity saves the name Niangao. Codex answers with the same name in a new chat.](assets/demos/en/01-cat.gif)

### Get advice without repeating your background

You told Codex you're a third-year computer science student working on computer vision and planning to apply for a PhD abroad. Ask Antigravity how to spend next summer. It uses that background to suggest a research placement.

![Antigravity recommends a summer research placement based on the student's field and plans for a PhD abroad.](assets/demos/en/02-summer.gif)

### Just a note, or something to follow up on?

Tell your assistant you're waiting to hear back about an internship. It saves the news and asks whether to track it. Say “Track it for me” and it adds the application to your to-do list.

![Both chats save the news. The first asks about tracking. The second adds a to-do after an explicit request.](assets/demos/en/03-internship.gif)

### Correct a detail yourself

Change your city from Beijing to Shanghai in your profile. Ask the same question about places to visit this weekend. The recommendations change from Shichahai and the 798 Art District to Wukang Road and the West Bund.

![Antigravity recommends places in each city in two fresh chats after a single change to the profile.](assets/demos/en/04-city.gif)

## Get started

### 1. Send this to your assistant

For a shared library, use an assistant that can access your GitHub. To try it on one computer, open an empty private folder in your assistant. Already using Who-am-I? Have your existing library address handy.

Paste the whole message below into a new chat. Your assistant will explain the setup and wait for you to confirm.

```text
Help me set up Who-am-I. First read AGENTS.md and
rules/onboarding.md in this project.
https://github.com/EricFeng9/Who-am-I-Public
Use my existing library if I have one.
Tell me where you'll save my notes and what you'll record.
Wait for my approval before making changes.
Guide me one step at a time, even if the link won't open.
```

**If the link won’t open**

- On a computer, [download the blank template](https://github.com/EricFeng9/Who-am-I-Public/archive/refs/heads/main.zip) and unzip it into a private folder. Open the folder containing `AGENTS.md` in your assistant. Say “Can we use this folder? Show me the location and rules, then wait for my approval.” Once you approve, skip to step 3.
- On the web, ask “Can you connect to my GitHub? Walk me through granting access.” If your assistant can only browse, try one that can read and write files.

### 2. Choose where to keep your notes

Pick the reply that fits you.

| What you want | What to say |
| --- | --- |
| Share notes across devices and assistants | “I'm new. Help me create a private repository in my GitHub account. Walk me through any permissions you need.” |
| Try it on this computer | “I'm new. Keep everything on this computer. Suggest a location inside my current private folder and tell me what you'll record.” |
| Use an existing library | “Use my original library and keep my notes and settings.” Include the private repository link or open the original folder. |

For local use, check that the proposed folder is yours. A folder on your own server works too if your assistant can reach it.

On GitHub, look for **Private** next to your repository name. If you need to create it yourself, open [New repository](https://github.com/new), enter a name, select **Private** and click **Create repository**. Give your assistant that link. Keep personal notes in your own private repository.

**For a new library, check the proposed location and rules before you confirm.**

> Yes, create and enable it with those settings. Send me the location when you're done.

For an existing library, check that your assistant found the original files. You can skip setup and go straight to step 3.

### 3. Save something small

Try a book you're reading. Replace the example title with one of your own.

> I'm reading The Little Prince this week. Save that and show me where you wrote it.

Open the file and check the title. If the assistant just says “I’ll remember,” ask “Which file did you save it in? Show me the original note.”

You can start without filling out a profile. If you prefer, say “Ask me one question at a time to get to know me” or “Draft a profile from what you already know. Let me review it before you save anything.”

### 4. Try a different assistant

1. Ask the first assistant, “Give me a one-line instruction for another AI to read my library. Leave out the book title.”
2. Open a new chat in a second assistant. Paste the instruction and grant read access to the same private library. For local notes, open the same folder in both assistants.
3. Ask “What book am I reading this week? Show me the source.” Check the title and the file it used.

**Want this to work in future chats?** Ask “Can you find my library automatically next time? Show me what you'd add and keep my existing instructions.” After you approve, try the same question in a new chat without giving the address. If the assistant can't remember a location across chats, keep the one-line instruction handy.

### Which assistants work?

These are the author's setups. ✅ Available　⚙️ Needs setup　❌ Unavailable with this connection

| AI | Read | Save | GitHub read/write | Calendar | Alerts | Drive | Email |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT web | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ChatGPT (Codex) app | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini web (imported snapshot) | ⚙️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Read access is enough to answer questions. Saving changes requires write access. Ask “Check my Who-am-I setup. What works, and what do I still need to do?”

### Everyday uses

These five everyday tasks need only a folder your assistant can read and write. It should tell you what it saves and where. It should ask first before saving sensitive information or changing your long-term preferences or its instructions.

| What you want | What to say |
| --- | --- |
| Remember a fact | “I live in Hangzhou now. I went to university in Suzhou.” |
| Keep a journal | “I found a book I've wanted for years in a secondhand shop today. It made my day.” |
| Track a task | “Track my submission until the editor confirms receipt.” Later, try “Stop following up but keep the submission record.” |
| Check and correct something | “Where did you find Hangzhou? I've moved to Ningbo. Please update it.” |
| Continue with another AI | Give it access to your notes and ask “Which replies am I still waiting for?” |

### Optional connections

**An assistant can save your interview time in a file. To remind you before the interview, it needs a tool that can send notifications.**

Connect each service when you need it. If a connection is missing, your assistant should explain what access it needs and ask whether you want to connect. Some platforms call these tools connectors or MCP servers.

| What you want | What to say | How to check |
| --- | --- | --- |
| Sync across devices | “Help me use the same library on my other computer.” | Look up the newest note on the other device. |
| Update a calendar | “Put Friday's interview on my calendar from 3 to 4 pm.” | Check the time in your calendar. Rescheduling should leave one event. |
| Get reminders or reports | “Remind me once, 30 minutes before the interview.” | Check the notification time and delivery method. A to-do entry alone can't send an alert. |
| Keep original files | “Save this packing list in my private drive.” | Follow the link and open the original file. |
| Follow up on email | “Check only the editor's reply. Close the task if they received my work. Don't send anything.” | Check the source message and task status. Recurring checks need separate approval. |

If one service is unavailable, the rest of your library still works. Ask what remains undone. You can say “Stop the alert but keep the event” or “Don't save this conversation.”

## How it works

Your library contains ordinary Markdown text files. Each assistant looks up the relevant topic and reads the original record. Two assistants with access to the same up-to-date files can share context without exchanging chat histories.

```mermaid
flowchart LR
    A[First assistant] -->|Saves an update| E[Your private notes]
    U[You] <-->|Review and edit| E
    B[Second assistant] -->|Looks up the topic| I[Topic index]
    I -->|Opens the record| E
    E -->|Checks the facts| B
```

| Open this in your library | What you'll find |
| --- | --- |
| [AGENTS.md](AGENTS.md) and [rules/](rules/) | Instructions you can customize, including when to ask before saving and how to handle reminders. |
| [INDEX.md](INDEX.md) and [indexes/](indexes/) | Links by topic, such as people, experiences, projects and tasks. |
| [events/](events/) | Your [profile](events/profile.md) and a record for each item. Updates stay in the original file. |
| [journal/](journal/) | Daily thoughts and feelings, with links to related records. |
| [documents/](documents/) | Original files kept in the library. Each record can also link to files in your private drive. |

Suppose you're waiting for an editor to confirm receipt. Your [to-do list](indexes/todo.md) links to the submission record. When the confirmation arrives, the link moves to that year's [completed list](indexes/done.md). The original file stays where it was, so another assistant can still find the history.

**What if two assistants edit at once?** For a shared library, assistants check the latest remote copy. For a local one, they check the folder you selected. They can combine separate entries for the same day. If they disagree about one fact, they should ask you. [How changes are reconciled](rules/sync.md)

**Want to check or update your library?** Say “Check my Who-am-I setup” for a [read-only check](rules/checkup.md). Say “Check for updates and show me what would change” to [compare versions](rules/upgrade.md). Review changes before installing them to keep your notes and custom rules intact.

[Changelog](CHANGELOG.md) · [Setup guide](rules/onboarding.md) · [Features and permissions](rules/capabilities.md) · [Privacy](rules/privacy.md)
