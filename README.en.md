<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>One identity. Any agent.</strong><br><a href="README.md">简体中文</a> · English</p>

## What is Who-am-I?

**Switch AI assistants without introducing yourself again.** Who-am-I is a template for keeping your personal notes in files you control. As you chat, your assistant records your experiences, preferences and plans. You can read the notes, edit them or give another assistant access.

**[Get started](#get-started)** · [Already have a library?](#existing-library) · [5 assistant setups](#which-assistants-work) · [User guide](docs/guide.en.md)

## See it in action

**Continue an interview practice session.** You never mention Book Finder in the new chat. Antigravity picks it up from the notes Codex saved.

![Codex records that you’ve rehearsed your introduction. Antigravity asks you to explain your Book Finder project.](assets/demos/en/02-interview.gif)

**Keep a journal as you chat.** The school paper picked your photo. Your journal captures how you smiled all the way back to the dorm.

![Antigravity links the accepted photo to an earlier rejection and saves how you felt in your journal.](assets/demos/en/01-journal.gif)

**See what’s left to do.** Train ticket booked. You still need to pick up your prints and hear back from your advisor.

![Your assistant crosses off the ticket and suggests picking up the photos while you wait for feedback.](assets/demos/en/03-tasks.gif)

**Look back on your year.** Your journal shows a shift from photographing the night market to getting to know the people in it.

![Codex traces the change from being too shy to ask for a photo to meeting a vendor every week.](assets/demos/en/04-year.gif)

**Change a line yourself.** Add “I want to build software for libraries” to your profile and a new assistant can use it in your introduction.

![A new assistant combines your updated goal with your degree and final project to draft an introduction.](assets/demos/en/05-my-files.gif)

## Get started

### 1. Send this to an assistant that can open and save files

There’s nothing to install. To try it locally, open an empty private folder in your assistant. To share notes across devices, we recommend a private GitHub repository.

```text
Help me set up Who-am-I. First read AGENTS.md and
rules/onboarding.md in this project.
https://github.com/EricFeng9/Who-am-I-Public
Use my existing library if I have one.
Tell me where you'll save my notes and what you'll record.
Wait for my approval before making changes.
Guide me one step at a time, even if the link won't open.
```

### 2. Check the location and rules

The public link above is for the blank template. Tell your assistant [where to keep your files](docs/guide.en.md#storage). Review the location and rules, and look for **Private** if using GitHub. If everything looks right, send this.

> I approve the location and rules you just showed me. Go ahead and set it up, then send me the address of my own library.

<a name="if-the-project-link-wont-open"></a>
<a name="if-your-assistant-asks-you-to-create-the-repository"></a>

[If the link won’t open](docs/guide.en.md#link-problems) · [Create a private GitHub repository](docs/guide.en.md#private-repository)

### 3. Save your first note

Use your own book title. Open the file your assistant links to and check the wording.

> I’m reading The Seed Atlas. Please save that and show me the note you wrote.

<a name="use-the-same-library"></a>
<a name="existing-library"></a>

### 4. Switch assistants

Start a fresh chat in the new assistant. Open the same folder or send it **your private repository link** and grant read access. Then paste this message.

```text
This is my existing Who-am-I library. Use read-only access.
Keep the exact spelling and capitalization of the path.
Follow AGENTS.md and INDEX.md here to find the source notes.
Keep my files and rules. Don’t start a new library or
change any settings.
```

Ask without giving away the title.

> What book am I reading? Open my note and show me the title and the original wording.

If the assistant opens the same note, you’re connected. To let it save updates too, grant write access and say “You can update this library now. Tell me each time you save something.”

[Connect automatically](docs/guide.en.md#automatic-access) · [Try a book club example](docs/guide.en.md#book-club)

### Which assistants work?

Based on the author’s setups. ✅ Available　⚙️ Setup required　❌ Unavailable

| AI | Read | Save | GitHub read/write | Calendar | Alerts | Drive | Email |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT web | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ChatGPT (Codex) app | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini web (imported snapshot) | ⚙️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

<a name="everyday-uses"></a>

**[5 core features](docs/guide.en.md#everyday-uses)** work with file access alone. Save updates, keep a journal, track tasks, check and correct notes, and switch assistants.

<a name="optional-connections"></a>

**[5 optional connections](docs/guide.en.md#optional-connections)** cover device sync, calendars, scheduled reminders, cloud attachments and email. Your assistant should ask before connecting a tool. A to-do entry alone won’t send a notification.

## How it works

Your notes are plain Markdown files. Assistants follow [AGENTS.md](AGENTS.md) to save updates and use [INDEX.md](INDEX.md) to find the source. They can share notes without exchanging chat histories.

After saving, your assistant should tell you what changed and where. Adding a task, scheduling a reminder or changing lasting preferences or rules requires your approval.

```mermaid
flowchart LR
    A[Codex] -->|Saves progress| M[Interview notes]
    U[You] <-->|Read and edit| M
    B[Antigravity] -->|Looks up project| I[Project index]
    I -->|Finds original| M
    M -->|Links to project| P[Book Finder]
    P -->|Informs next question| B
```

| In your library | What’s inside |
| --- | --- |
| [events/](events/) | Your profile and the original record for each topic. Updates go in the same file. |
| [journal/](journal/) | Journal entries by date. |
| [indexes/](indexes/) | Links to people, projects, tasks and other notes. |
| [documents/](documents/) | Original attachments stored in your library. |

[User guide](docs/guide.en.md) · [Privacy](rules/privacy.md) · [Sync](rules/sync.md) · [Upgrades](rules/upgrade.md) · [Changelog](CHANGELOG.md)
