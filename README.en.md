<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>One identity. Any agent.</strong><br><a href="README.md">简体中文</a> · English</p>

## What is Who-am-I?

**Keep your notes in your own hands. Pick up where you left off, even when you switch AI assistants.**

You spent an evening practicing for an interview. You talked about your experience, rehearsed your introduction and picked a project to discuss next time. The next day you open a different assistant. All you want to say is “Let’s keep practicing.” How do you get it up to speed?

Who-am-I gives you a set of folders and instructions for organizing notes about your life. Chat as usual. With your permission, your assistant writes down useful details in a place you choose. Give another assistant access to those same files and it can find your interview notes and ask the next question.

Those files are your **personal memory library**. You can open them, edit a sentence, make a backup or give one assistant read-only access. Even if you use just one AI, the same files can help you keep a journal, track unfinished tasks and look back on your year.

**No coding or Who-am-I installation required.** All you need to start is an assistant that can open a file you choose and save changes back to it. Try a private folder on your computer, or use your own private GitHub repository to share the files across devices.

[See it in action](#see-it-in-action) · **[Try it yourself](#get-started)** · [Use an existing library](#existing-library) · [5 everyday uses](#everyday-uses) · [5 optional connections](#optional-connections) · [How it works](#how-it-works)

[Check support for ChatGPT web, Muse, Codex, Antigravity and Gemini web](#which-assistants-work)

## See it in action

Imagine you’re in your last year of college. You love photography and you’re preparing for an internship interview. All five examples use the same set of notes. You stay in your usual AI chat. The panels labeled Who-am-I show the notes and lists you can open yourself.

### 1. Share some good news and find it in your journal

“The school paper picked my night market photo! I met Lin, the editor. I smiled the whole way back to the dorm.”

You never asked for a journal entry. Antigravity recorded what happened, linked it to your earlier submission that didn’t make the cut, and kept the bit about smiling on the way home in your journal. Then it told you what it saved.

![Antigravity links the accepted photo to an earlier rejection and saves the walk back to the dorm in the journal.](assets/demos/en/01-journal.gif)

### 2. Start interview practice in Codex and continue in Antigravity

You told Codex you’d finished practicing your introduction. Next time you want to explain Book Finder, your final project. It helps people find a library book by taking a photo of its cover.

In a new Antigravity chat you ask to pick up the interview practice. **You never mention the project by name.** Antigravity reads your notes and asks what led you to build Book Finder and how you approached it.

![Codex saves the plan to practice explaining Book Finder. Antigravity asks about that project in a new chat.](assets/demos/en/02-interview.gif)

### 3. Train ticket booked. What else is left before the trip home?

Over the past few days you’ve asked your assistant to track three things. Now you say, “I bought my train ticket home. What’s still on my list?”

Your assistant crosses off the ticket and sorts out what you can do today and what needs to wait. You can pick up your exhibition prints. Your thesis draft is still with your advisor.

![The ticket is checked off. Two tasks remain, picking up prints and waiting for thesis feedback.](assets/demos/en/03-tasks.gif)

### 4. Ask what changed over the course of a year

“Look back through my year. What changed most about my photography?”

In January you walked around the night market three times, too shy to ask anyone for a photo. In June the noodle vendor joked that you should make him look thinner next time. In October you decided to get to know one vendor a week. In December the paper picked your photo.

After reading those entries, Codex said, **“You went from wanting to capture what the market looks like to wanting to know the people in it.”**

![Four entries from the year help Codex explain the shift from photographing the market to getting to know its vendors.](assets/demos/en/04-year.gif)

### 5. Edit a line yourself and see a new assistant use it

You open your profile and add “I want to build software for libraries.” Save it, give a new assistant read-only access, and ask for a two-sentence introduction for a job interview.

It brings together your degree, Book Finder and the career goal you just added. **You can see exactly what the assistant drew on and change it yourself.** If you stop using that assistant, you keep the files.

![A new assistant uses the line you added to your own profile along with your degree and project to draft an introduction.](assets/demos/en/05-my-files.gif)

## Get started

Try one small experiment. **Have one assistant save the title of a book you’re reading, then ask another one to find it.** If you only use one assistant, you can try this in two separate chats.

Already have a Who-am-I library? [Connect a new assistant to your existing files](#existing-library) and skip setup.

### Step 1. Open an assistant you already use

**To try it on your computer, you can skip GitHub.** Create an empty folder such as “My notes”. Open a desktop assistant like Codex or Antigravity, choose **Open folder** or **Open project** and select your new folder. To keep files on this computer alone, choose a location that isn’t shared or synced to a cloud drive.

**For a web assistant or several devices, we recommend GitHub.** Open the assistant you normally use and have your GitHub account ready. A private GitHub repository is like a folder online. You control which people and tools you let in.

Unsure what your assistant can do? Try the next step. If it can only chat, [check the list of assistants](#which-assistants-work) for other options.

### Step 2. Send this full message

```text
Help me set up Who-am-I. First read AGENTS.md and
rules/onboarding.md in this project.
https://github.com/EricFeng9/Who-am-I-Public
Use my existing library if I have one.
Tell me where you'll save my notes and what you'll record.
Wait for my approval before making changes.
Guide me one step at a time, even if the link won't open.
```

The link above points to the **public, blank template**. Your assistant reads the instructions there. Your journal and personal notes belong in your own private location.

Your assistant might first ask if you have a library. It might also offer a plan right away, such as “I can use this folder, keep notes and a journal here, and tell you each time I save something. Is that OK?” If it has already proposed a location and rules, review them in step 3. [If the link won’t open, try these options.](#if-the-project-link-wont-open)

### Step 3. Choose a location and check the plan

If you already have a suitable proposal, skip to the two checks below. If your assistant asks where to save your notes, pick one of these replies.

**To use several devices or assistants**, try this.

> This is my first time. I want a private repository in my GitHub account. Show me where the files will go and what rules you’ll use. Wait for my approval before creating it. Walk me through any clicks I need to make.

**To try it on this computer**, use this one.

> This is my first time. I want to keep the files on this computer. Show me the exact folder and the rules first. Wait for my approval before creating anything.

You can also use your own network drive or another private storage service if your assistants can read and write the files there.

**Check two things before saying yes.**

1. **Where will the files go, and who can see them?** On your computer, check that the proposed location is inside the folder you chose. On GitHub, check that it’s your account and that the new repository will be **Private**. Keep personal information out of this public project and any public copies.
2. **What will the assistant do?** By default, it can save useful updates and journal entries, and it must tell you when it does. You decide which items to track and whether to get reminders. It should ask separately before saving sensitive details, changing long-term preferences or altering how it works in future chats.

If the location and rules look right, send this.

> I approve the location and rules you just showed me. Go ahead and set it up, then send me the address of my own library.

If you need to create the repository yourself, [follow these steps](#if-your-assistant-asks-you-to-create-the-repository).

**Keep the address it gives you.** It should be a link under your GitHub account or the location of a folder on your computer. Open it and look for `AGENTS.md`, `INDEX.md`, `events` and `journal`. On GitHub, look for **Private** beside the repository name. This is the address to give your next assistant.

### Step 4. Save one note and open it yourself

Replace the title with a book you’re reading. Pick something that doesn’t appear on this page. A movie or another harmless detail works too.

> I’m reading The Seed Atlas. Please save that and show me the note you wrote.

Open the file your assistant links to and check the title. If it just says “I’ll remember that,” ask again.

> Which file did you save it in? Please reopen it and show me the exact text and the location.

**When you see the note in your own folder or private repository, you’re up and running.** You can leave your profile blank for now. Calendar and email can wait too.

<a name="use-the-same-library"></a>

### Step 5. Pick up with another assistant

1. **In the first chat**, say “Write a read-only instruction for another AI. Fill in the location of my library. Leave out the book title and other personal details.”
2. **Give the second assistant access to the same files.** For local notes, open the folder where the files were saved. For GitHub, grant this assistant read access to your private repository. A link alone doesn’t give it permission.
3. **Open a fresh chat.** Paste just the instruction from your first assistant. Leave the rest of the chat behind and ask this question.

> What book am I reading? Open my note and show me the title and the original wording.

Check both the title and the source. If the link opens the file you saved, both assistants found the same note. Want the second one to save updates too? Check it has the right library before granting write access.

### It found the book. What can it help me do next?

Try letting the second assistant work with details the first one saved. Here’s how that might go if you’re preparing for a book club. Use a real plan of your own when you try it.

**Go back to the first assistant and share your plan.**

> I’m presenting the book I’m reading at next week’s book club. I have five minutes, and I mostly want to talk about why I chose it. Save that so we can pick it up next time.

**Once it confirms the save, switch assistants.** Open a fresh chat and connect the same library as in step 5. Then ask this.

> Let’s pick up my book club prep. How should I divide up my time?

Your question leaves out the title, the time limit and the focus. Here Antigravity found all three in the note Codex saved. It suggested spending **half of your five minutes on why you chose the book**.

<a name="existing-library"></a>

### How do I connect an existing library?

Send your new assistant the link to **your private repository** and grant read access, or open the original folder in a desktop assistant. Then send this.

```text
This is my existing Who-am-I library. Use read-only access.
Keep the exact spelling and capitalization of the path.
Follow AGENTS.md and INDEX.md here to find the source notes.
Keep my files and rules. Don’t start a new library or
change any settings.
```

Ask something only your notes could answer, like “Which project have I been working on? Show me the note you used.” If the assistant can’t see it, [check the address and permissions](#if-the-project-link-wont-open) before you try anything else.

### Do I have to send the address every time?

Some assistants remember a chosen folder. Others can read a short message at the start of each chat, often called *custom instructions*. To try that, ask your assistant.

> Can you find my library automatically when we talk about my life? Show me what you’d add, where you’d put it and which chats it would affect. Keep my existing settings and wait for my approval. If I need to do it myself, show me where to click and what to paste.

Once you’ve approved the change, open a fresh chat **without pasting the address**. Ask for the book and its source again. If it still needs the address, keep the read-only instruction from step 5 handy for future chats.

### Everyday uses

These **five core features** only need an assistant with permission to read and write your files. Talk normally. Your assistant chooses where to put each detail and should tell you what it saved and where.

| What you want | What to say |
| --- | --- |
| Share your background and progress | “I volunteer at the library. Lately I’ve been helping kids find picture books.” Later, ask “Can you use my recent experience to help me answer an interview question?” |
| Keep a journal and look back | “I ran the whole book club on my own for the first time. I’m tired but proud.” At the end of the month, ask “When did I feel proud this month? Show me what I said.” |
| Track a task and close it | “Keep my submission on my list until the paper replies.” Later, say “The editor got back to me. Cross that off.” |
| Check a source or correct a detail | “Where did you read that I still volunteer? I finished last month. Update that and keep my earlier experience.” |
| Continue with a different AI | Give it access to the same notes. Then ask “Where did we leave off? Use my experience to make my interview answer sound more natural.” |

**Need to pick something up later?** Add “Please save that so we can continue next time.” Open the file your assistant links to and check that it got the dates and progress right.

**Want a head start?** Ask your assistant to get to know you one question at a time. If it has access to earlier material, choose what to include. Try “Use only what we just discussed about the book club. Show me a draft and let me pick what to save.”

**What goes on the to-do list?** If you say “I sent the paper my photos,” your assistant can save the news and ask if you’d like to track a reply. You can also say “Please track this,” “Just note it, no reminders,” or “Keep this chat out of my library.” That last request applies to Who-am-I. Your AI platform has its own chat history settings.

### Optional connections

Saving “I have an interview on Friday” takes file access. Sending you a notification at 2:30 on Friday takes a tool that can actually reach you then.

Set up these **five optional features** as you need them. Say what you want to do. Your assistant should check its available tools, explain any extra access it needs and ask before connecting a service. Platforms may call these tools *connectors* or *MCP servers*.

| What you want | What to ask | How to check |
| --- | --- | --- |
| Share files across devices | “My library is on my computer. How can I read the latest notes on my phone?” | Look up the newest entry on your phone. Both devices need access to the same files or a service that keeps copies in sync. |
| Add a calendar event | “Put this Friday’s interview on my calendar from 3 to 4 pm.” | Open the calendar you chose. Check the date, time and time zone. |
| Receive reminders or reports | “Remind me once, half an hour before the interview.” | Check the alert time and where it will appear. A task on a list can’t send a notification by itself. |
| Keep original attachments | “Save this portfolio in my private drive and link it to this interview.” | Follow the link from the interview note and open the original file. |
| Check for replies | “Check only for a reply to my submission. If there’s one, close the task. Don’t reply for me.” | Check the source email and the task status. Regular checks require separate permission. |

No calendar? Save the interview details now. No mailbox access? Just tell your assistant when you get a reply. Ask it to distinguish what it saved from what it still needs your help to do.

### Which assistants work?

Start with the first two columns. **Read** means you can ask about existing notes. **Save** means the assistant can write an update back to your files. Local folders work without GitHub. A web assistant may need a connector just to reach the files.

These are the setups the author has used. ✅ Available　⚙️ Setup needed　❌ Unavailable in this setup

| AI | Read | Save | GitHub read/write | Calendar | Alerts | Drive | Email |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT web | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ChatGPT (Codex) app | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini web (imported snapshot) | ⚙️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

An imported snapshot is like a photocopy. Changes to the original won’t appear in the old copy. To check your own account, ask “Which Who-am-I library can you open? Can you save updates? What still needs my help? Just check, don’t change anything.”

### Will my new assistant see my old chats?

Who-am-I passes information through files. Your new assistant can use what was saved and what you let it read. It doesn’t get your whole chat history through this template.

**Check what’s in a folder before granting access.** Even when files are stored locally, the AI service you choose can process the content it reads. If you only want to share one document, give it that document on its own. To check the source of an answer, ask “Can you open the original note you used?”

### If the project link won't open

- **On a computer**, [download the blank template](https://github.com/EricFeng9/Who-am-I-Public/archive/refs/heads/main.zip) and unzip it in a new private folder. Open the folder that directly contains `AGENTS.md` in your assistant. Say “I’ve unzipped the blank template into this private folder. Read AGENTS.md and rules/onboarding.md here. Tell me how you’ll use this folder and wait for my approval.” Review the plan as in step 3. Once it’s enabled, try saving your first note. If your assistant says it can’t run commands, ask it to use just the file tools in the current folder and tell you what it couldn’t do.
- **On the web**, ask “Can you connect to GitHub? Walk me through granting access to just my library.” If the assistant can only view pages or read uploads, it can still draft notes. Use an assistant with write access to save them.
- **If an assistant has read-only access**, it can answer questions about existing records. To save updates, ask which folder or repository needs write access. Grant it only for your own library.
- **If a new assistant can’t find your records**, check the address first. A web assistant usually can’t use a path on your computer. For local files, open the original folder and say “Start in this folder. Keep the exact capitalization of the path and use INDEX.md to find the original entry.” On GitHub, check whether the new assistant can read that specific private repository.

### If your assistant asks you to create the repository

1. Sign in to GitHub, open [New repository](https://github.com/new) and select your own account under **Owner**.
2. Enter a **Repository name**, such as `who-am-i`. Choose **Private**. Leave the repository empty for now, without a README, license or other files.
3. Click **Create repository**. Check for the **Private** label next to the name. Copy the page address from your browser and send it to your assistant. [GitHub’s illustrated instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
4. Ask the assistant to verify the empty repository and show you which files and rules it will add. Approve the plan, let it finish, then try step 4. Use the platform’s authorization screen and limit access to this repository when possible. Keep passwords, verification codes and access tokens out of chats.

## How it works

Think of a notebook with a table of contents. You can open it, change a line and let another assistant look up the same page. Most files use Markdown, a plain text format you can read with a regular text editor. Those files end in `.md`.

In the interview example, Codex wrote “Introduction done, practice explaining the project next” in the interview notes and linked to the Book Finder project. When you asked to keep practicing, Antigravity followed the project index to the interview notes and read the relevant project details. It could ask the next question without a copy of your old conversation.

```mermaid
flowchart LR
    A[Codex] -->|Saves progress| M[Interview notes]
    U[You] <-->|Read and edit| M
    B[Antigravity] -->|Looks up project| I[Project index]
    I -->|Finds original| M
    M -->|Links to project| P[Book Finder]
    P -->|Informs next question| B
```

### Where can I see my own notes?

Start with `INDEX.md` in **your own library** and follow the links. The links in this table show the public template.

To try the fifth demo, open `profile.md` inside `events`. Add a line about yourself under the education and work heading (`教育与工作`), save it and ask your assistant to reread the file.

| Open this file or folder | What you’ll find |
| --- | --- |
| [INDEX.md](INDEX.md) and [indexes/](indexes/) | The main table of contents and lists by topic. Look up [people](indexes/people.md), [projects](indexes/projects.md) or the reasons behind your [decisions](indexes/decisions.md). |
| [events/](events/) | Your [profile](events/profile.md) and individual records. Your assistant checks dates and current progress in the original notes before answering. |
| [journal/](journal/) | Thoughts and memories by date. Choose a day in the [journal index](indexes/journal.md) and follow links to what happened that day. |
| [documents/](documents/) | Originals you keep in your library. If a file lives on a private drive, the relevant note can link to it. |
| [AGENTS.md](AGENTS.md) and [rules/](rules/) | Instructions for your assistants, including what to ask about, how to save notes and how to find them later. You can customize these. An assistant should show you proposed changes and get your approval first. |

### What happens to an old note when something changes?

When you ask to track that train ticket, the assistant gives the task its own record with a title, a stable identifier (`id`) and a progress field (`status`). The [to-do list](indexes/todo.md) links to that record.

When you say “I bought it,” the assistant adds the outcome to the same file, updates its status and moves the link to the year’s [completed list](indexes/done.md). Later you can still ask when you bought the ticket. If you edit a note yourself, change the text and keep the file name and identifier intact so the links keep working.

### Can two assistants overwrite each other?

For cloud storage, assistants should read the latest version in the repository you chose before writing. For local use, they should open your chosen folder. Two journal entries can share a date. If one note says the interview moved to Wednesday and another says Thursday, the assistant should ask you before changing either one. [Read the sync rules](rules/sync.md)

### How can I move, disconnect or upgrade?

- **Move your files.** Back up the whole folder and copy it to the new private location. Have an assistant open a recent note there. Once you’ve checked it, point your other assistants there and make future edits in that one place.
- **Disconnect one assistant.** Revoke its file or repository access and remove the instructions you added on that platform. Keep your files and continue using them with any other assistants you’ve authorized.
- **Check for updates.** Say “Check my library and look for a newer version. Show me what would change before you make any edits.” Review the proposed changes and approve an upgrade that keeps your notes and custom rules.

[Changelog](CHANGELOG.md) · [Setup](rules/onboarding.md) · [Features and permissions](rules/capabilities.md) · [Privacy](rules/privacy.md) · [Checkup](rules/checkup.md) · [Upgrades](rules/upgrade.md)
