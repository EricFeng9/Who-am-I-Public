<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>One identity. Any agent.</strong><br><a href="README.md">简体中文</a> · English</p>

## Switch assistants without starting over

Who-am-I is a template for a personal memory library you control. Keep the stories you've shared, decisions you've made and things you're waiting on in files you can open and edit. Give another assistant access to the same files and pick up where you left off.

[Get started](#get-started) · [5 core features](#core-features) · [5 optional integrations](#optional-integrations) · [How it works](#how-it-works) · [Check and update](#check-and-update)

**5 ways to connect** · In the author's setups　✅ Available　⚙️ Setup needed　❌ Unavailable on this path

| AI | Read | Save | GitHub read/write | Calendar | Alerts | Drive | Email |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT web | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ChatGPT (Codex) app | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini web (imported snapshot) | ⚙️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

## Get started

Send this to an assistant that can work with files or repositories.

```text
Read AGENTS.md at https://github.com/EricFeng9/Who-am-I-Public first. Follow its setup guide to connect my private library or create one. Explain the location and rules in three sentences, then wait for my confirmation. Guide me one step at a time.
```

**Starting fresh?** We recommend a separate **private** GitHub repository. A local folder or your own NAS works too. Keep personal details out of the public template. There's no Who-am-I app to install.

**Can't open the link?** Ask your assistant to guide you through connecting GitHub, or open the blank template folder in an assistant with local file access. Wait until it has read the rules and explained where it will store your files before you confirm.

**Already have a library?** Give your new assistant the address of your **private library** or a folder it can access. Ask it to use that library. Read-only access is enough to try your first question.

Once you approve the setup, start chatting. You can also ask for a short introduction or let your assistant draft a profile from memories you choose to share. You can skip the profile and calendar entirely. [Setup instructions for agents](rules/onboarding.md)

## Try another assistant

Tell Antigravity your cat's name once. Ask it for a one-line instruction to give another assistant read-only access. Paste that instruction into a **new Codex chat**, allow access to the same private library and ask, “What's my cat's name again?”

![Antigravity saves the name Niangao. Codex answers with the same name in a new chat.](assets/demos/en/01-cat.gif)

### Correct a detail yourself

Change the city in your profile from Beijing to Shanghai. Ask the same question in two fresh chats and watch the weekend suggestions change.

![Antigravity suggests Beijing's 798 Art District and Shichahai before the edit, then Wukang Road and the West Bund in Shanghai.](assets/demos/en/04-city.gif)

<details>
<summary>Just an update, or something to track?</summary>

Add “Track it for me” to the same message to put an application on your to-do list.

![Both chats save the news. The first asks about tracking. The second adds a to-do after an explicit request.](assets/demos/en/03-internship.gif)

</details>

<details>
<summary>What should I do next summer?</summary>

Tell Codex about your degree, research interests and plans for a PhD. Ask Antigravity how to spend your summer.

![Antigravity recommends a summer research placement based on the user's computer vision background and plans for a PhD abroad.](assets/demos/en/02-summer.gif)

</details>

## Core features

All five work with ordinary text files in a private location your assistant can read and write.

| Feature | What you can do |
| --- | --- |
| Profile and lasting memories | Keep track of people, projects, decisions and how your thinking changed. |
| Journal | Keep highlights and feelings from everyday conversations. Say “Don't save this” at any time. |
| To-dos and progress | Record plans and pending results. Choose which ones to follow up on. |
| Find and correct | Inspect the source of an answer. Edit the file yourself or ask for a correction. |
| Continue across assistants | Let another assistant read the latest records without forwarding your chats. |

**Your assistant tells you what it saves.** If a follow-up or reminder might help, it asks first. Clear requests can go ahead. No answer means the update stays a note. You can stop notifications while keeping a task open.

Your assistant shows you proposed changes to operating rules, lasting preferences and cross-session instructions and waits for approval. Sensitive details require separate confirmation.

## Optional integrations

**Saving an interview time takes a file. Sending an alert takes a notification service.**

| Integration | What it needs | Without it |
| --- | --- | --- |
| Cross-device sync | A shared remote, Git or a private sync service | Work locally and see which changes haven't synced. |
| Calendar sync | Permission to read and write your chosen calendar | Dates stay in the library. |
| Reminders and reports | A scheduler, calendar alerts or a background service | No guaranteed push notification. You can ask for a follow-up in your next chat. |
| Cloud files | An authorized drive or attachment service | Keep originals locally where permitted. Missing files stay marked for archiving. |
| External updates | Access to a source such as email, plus a trigger for recurring checks | Tell your assistant the news and it can update the same record. |

Use tools you already have. When a missing capability would help, your assistant explains what it needs and can guide you through an MCP tool or connector. Local files need no additional service. Web assistants may need a connector just to reach your library.

## How it works

Who-am-I uses Markdown, relative links and instructions for the assistant. Open the files in a text editor. The core needs no database, embedding service or dedicated server.

```mermaid
flowchart LR
    A[Assistant A saves an update] --> E[Original record in your library]
    U[You review and edit] <--> E
    B[Assistant B gets a question] --> I[INDEX.md selects a topic]
    I --> S[Relevant index]
    S --> E
    E --> R[Assistant B checks the source and answers]
```

| Location | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) and [rules/](rules/) | Instructions for setup, consent, retrieval, updates and verification. |
| [INDEX.md](INDEX.md) and [indexes/](indexes/) | Find the right source by topic. Entries use stable titles, categories, keywords and links. |
| [events/](events/) | One record per subject, with a stable ID and path. Updates stay in the same file. |
| [journal/](journal/) | Daily thoughts and feelings, with links to related records. |
| [documents/](documents/) | Originals stored with the library. External files are referenced from their records. |

**How can another assistant pick up the thread?** Say “I applied for an internship. Track the interview invitation for me.” Your assistant saves the application, marks the follow-up as waiting and links it from the to-do index. Ask another assistant “What am I waiting for?” and it follows that link to check the latest status. When the invitation arrives, the link moves to the completed index for that year. The original file stays put.

**What if two assistants edit at once?** A shared library uses the latest version on your chosen remote. A local library uses your chosen folder. Assistants check for changes before saving, preserve independent updates and ask when the same fact has conflicting versions. They read the result back. [Conflict handling](rules/sync.md)

**Do I have to connect every time?** An assistant with custom instructions may be able to remember the library location. It shows you the exact text and scope first, preserves existing instructions and gives you steps to paste the text yourself when needed.

## Check and update

- **“Check my Who-am-I setup.”** A [read-only check](rules/checkup.md) reports access, evidence of write capability, index health and integrations. Anything it can't verify is marked accordingly.
- **“Are there updates for Who-am-I?”** [Check for changes](rules/upgrade.md) against the published template. Review the proposed changes before upgrading. Keep your records, files and custom rules.

[Changelog](CHANGELOG.md) · [Capabilities](rules/capabilities.md) · [Privacy](rules/privacy.md)
