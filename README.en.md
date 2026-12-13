<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>
<p align="center"><strong>Switch AI assistants without starting over.</strong></p>

Who-am-I lets different AI assistants share a private library of notes about you. Your preferences, plans and progress stay in ordinary text files. **You decide where they live and which assistants can read or edit them.**

Chat as usual. Your assistant saves the details worth remembering. When plans change, it updates [the original note](#event-records) so the next assistant can pick up where you left off.

[Quick start](#quick-start) · [Connect an existing library](#connect-an-existing-library) · [Supported assistants](#supported-assistants-and-features) · [Library design](#library-design) · [Privacy](#privacy-and-permissions) · [Upgrades](#upgrade-your-library) · [Help](#help)

## Everyday examples

### Pick up a conversation in another app

You tell ChatGPT that one of Saturday’s dinner guests is vegetarian and another avoids spicy food. In a new chat with Muse, you just ask, “What should I cook for my guests on Saturday?” Muse suggests a mild menu with two vegetarian dishes.

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/en/small-01-cross-ai-dinner.gif">
  <img alt="ChatGPT saves the guests’ dietary restrictions. Muse suggests mild dishes including tofu with mushrooms and garlic greens in a new chat." src="assets/demos/en/01-cross-ai-dinner.gif">
</picture>

### Keep a moving checklist up to date

ChatGPT puts three things on your moving checklist. A few days later, you tell Muse you bought boxes and canceled your internet service. Muse checks off both items on the same list. All that’s left is to book the movers.

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/en/small-02-progress-moving.gif">
  <img alt="ChatGPT starts a moving checklist. Muse checks off buying boxes and canceling internet service. Only booking the movers remains." src="assets/demos/en/02-progress-moving.gif">
</picture>

### Edit a note yourself

You open the note about Mom’s birthday and change her gift from tea to sneakers. When you ask Muse for help writing the card, it mentions her daily walks in her new shoes. You never had to tell Muse what you bought.

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/en/small-03-edit-yourself-gift.gif">
  <img alt="You change tea to sneakers in the birthday note. Muse mentions the new shoes in the card without needing a hint." src="assets/demos/en/03-edit-yourself-gift.gif">
</picture>

## Quick start

There’s nothing to install. Send this message to [an assistant that can read and write files or GitHub repositories](#supported-assistants-and-features). If you already have a library, [connect it here](#connect-an-existing-library).

```text
Use AGENTS.md in this template to set up my private
Who-am-I library. Name it who-am-ai.
https://github.com/EricFeng9/Who-am-I-Public
First, tell me where it will live and what you’ll save.
Wait for my approval. Once it’s ready, give me a message
with the location for another assistant to use it read-only.
```

Your assistant will suggest where to keep your notes, who can access them and what to save. Choose a location that works for you.

- **On one computer**, ask it to create a separate folder on that computer.
- **On your phone and computer**, use a **private** GitHub repository in your own account. Check that both assistants can access it. The public repository linked above holds the blank template.

Once you’re happy with the plan, tell the assistant to go ahead. **Keep the message with your private library’s location.** You’ll use it to connect your next assistant.

If your assistant can’t open the link, [use a local copy of the template](#start-with-a-local-copy-of-the-template). If it can’t create a repository, [create a private one yourself](#create-a-private-github-repository).

### Save your first note

Try the dinner example, or use a plan of your own.

> Remember this for Saturday. Four friends are coming over for dinner. One is vegetarian, and one avoids spicy food.

Wait for the assistant to tell you what it saved and where. Then open a different assistant.

### Connect an existing library

Give the new assistant access to **the same folder** or let it read your private GitHub repository. Send it the message you saved during setup. If you no longer have that message, share the location and say, “Use my existing Who-am-I library. Start with read-only access.”

Ask something the notes can help with. For the dinner example, leave out the dietary restrictions.

> What should I cook for my guests on Saturday?

Then ask, “Which note did you use? Show me the original.” Check the note against the answer. Give the new assistant write access only if you want it to update your notes too.

## Supported assistants and features

Both assistants need access to the **same up-to-date library**. Read access is enough to look things up. Saving changes requires write access.

These are the results with the author’s accounts and settings. ✅ Available　⚙️ Requires setup　❌ Unavailable

| Assistant | Read notes | Write notes | GitHub read/write | Calendar | Reminders | Cloud storage | Email |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT web | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ChatGPT (Codex) desktop | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini web (imported snapshot only) | ⚙️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

**Core features** work with file access alone. Your assistant can save updates, keep a journal, look up and correct notes, and manage a to-do list.

**Optional features** such as syncing a calendar, sending reminders, storing files in the cloud or searching email require a tool you authorize. Some platforms use a connector or an MCP server. Your assistant can suggest one when you need it.

## Library design

### Inside your private library

Your assistant interprets the conversation, organizes your notes and looks things up. Who-am-I gives assistants a shared folder structure and rules for finding and updating the right note. The core features need no database or background service.

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/en/small-architecture.svg">
  <img width="100%" src="assets/diagrams/en/architecture.svg" alt="ChatGPT writes, you read and edit, and Muse reads the same private library. It holds rules, indexes, event records, a journal and files.">
</picture>

An assistant starts with `AGENTS.md` to learn your instructions. It opens the relevant files in `rules/` for the task at hand. The notes are plain Markdown files you can open in any text editor.

### Event records

An **event record** is the original note that you and your assistants keep up to date about one thing. It can describe an experience, a decision, a project or a person.

Buying boxes, canceling internet service and booking movers can each be finished separately, so each gets its own record. Booking the movers may take several conversations. The request and the confirmation both go in the same record.

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/en/small-meta-event.svg">
  <img width="100%" src="assets/diagrams/en/meta-event.svg" alt="The moving plan, to-do list and journal link to events/moving-truck.md. The task has ID moving-truck and status waiting until the movers confirm.">
</picture>

If your moving plan, to-do list and journal all say “waiting for confirmation,” it’s easy to miss one when the movers confirm. The next assistant might read the outdated copy. Linking all three to the original note lets you update the booking once.

- **“Did the movers confirm?”** The assistant checks the latest entry in the event record.
- **“How did I feel that day?”** It reads that day’s journal entry.
- **“Where’s the booking screenshot?”** If you saved the file, the assistant can find the original through the record’s `attachments` field.

Each record is a Markdown file in `events/`. Its header includes a unique `id` and a `type`. The body keeps the sources, progress and outcome. This booking has the ID `moving-truck`. If you move again next year, the new booking gets a different ID even if the title is identical.

### Finding the original note

Before saving the dinner plans, ChatGPT checks for an existing note by topic and date. It updates a match or creates a new record. It keeps the dietary restrictions with that dinner so a guest’s vegetarian diet doesn’t become your personal preference.

When you ask Muse for a menu, it starts at `INDEX.md`, opens the experiences index and follows the “Dinner with friends” link to the original note.

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/en/small-lookup.svg">
  <img width="100%" src="assets/diagrams/en/lookup.svg" alt="Muse follows INDEX.md to indexes/experiences.md and opens events/dinner.md to check the dinner guests’ dietary restrictions.">
</picture>

Indexes contain stable titles, keywords and links. Even if dinner moves to Sunday, the same link opens the updated note. Muse can find the details without reading years of journal entries.

If the assistant already knows the path, it can open the note directly. If a search comes up empty, it tries a different keyword or date. If it still can’t verify the answer, it tells you what’s missing.

### Manual edits and syncing

Another assistant sees your edits the next time it reads the saved note. If your library lives on GitHub, sync local edits to your private repository first.

After you edit the birthday note, an assistant should answer “sneakers” when you ask about the current plan. If the note still mentions the original idea, it can also tell you that you first considered tea.

**When edits overlap**, the assistant checks the latest copy before saving. If you changed the guest count and the assistant added dietary restrictions, it can keep both edits. If one edit moves dinner to Friday and another to Sunday, it should ask which date to keep.

### Tracking a task to completion

“I’m moving this month” can go in your notes. Your assistant adds a `status` to the relevant record and puts it on your to-do list only when you ask for follow-up or agree to it.

For the moving example, **the booking is complete when the movers confirm**. Sending a request is an intermediate step.

| What you say | Record status | Where it appears |
| --- | --- | --- |
| “Add booking the movers to my list.” | `pending` | To-do list |
| “I sent the request. They haven’t confirmed.” | `waiting` | Still on the to-do list |
| “The movers confirmed. We’re booked.” | `completed` | This year’s Done list |

Todo and Done are indexes. A task appears in only one at a time. When you finish a task, the assistant moves its link from Todo to that year’s Done list. If the movers cancel and you ask the assistant to keep tracking it, the link goes back to Todo. The record keeps its ID and path.

If you say “Stop tracking this,” the assistant ends follow-up (`terminated`) and keeps the history. Canceling the booking itself is a separate decision.

## Privacy and permissions

**You keep the files.** You can move the whole library from your computer to a private repository or network drive (NAS). The notes use relative links, so keeping the folder structure intact preserves the links. Give your assistants the new location and check that they can open it.

**You choose who can read and write.** For example, you can let ChatGPT take notes and give Muse read-only access. The platform you authorize may process what it reads. Grant each trusted assistant only the access it needs.

**You decide what gets saved.** Once authorized, the assistant can record updates and journal entries as you chat. It tells you what it changed and where. It must ask before saving sensitive information or changing long-term preferences or behavior rules.

To leave a conversation out of your library, say “Don’t save anything from this chat to Who-am-I.” The chat platform manages its own history separately.

**You can customize the rules.** For example, “Always ask before adding a journal entry.” The assistant must show you the proposed change and where it applies, then wait for your approval.

## Upgrade your library

**Updates to the public template don’t automatically change your private library.** Keep using the library you have. Avoid copying a new template over your files. If only the README or examples changed, you can skip the upgrade.

### Check for updates first

Send this to an assistant that can already read your private library.

```text
Check my private library using rules/upgrade.md in this template.
https://github.com/EricFeng9/Who-am-I-Public
Show me my version and the available version. List the files
and behavior that would change, and flag anything I need to decide.
Only check. Don’t edit files or send private data to the public repo.
```

The assistant reads your library’s `VERSION` file and compares it with the public version, release notes and relevant files. It checks `main` by default. You can specify a release instead. If it can’t verify the official version, it tells you why.

- **Same version.** No reinstall is needed. If your library is newer, the assistant won’t automatically downgrade it.
- **No version file.** The assistant lists differences individually and preserves anything you may have customized.
- **New version available.** Review the proposed changes. For example, if a new rule allows automatic journal entries and you prefer to be asked first, tell the assistant to keep your rule.

### Approve the changes you reviewed

Review the target version, files and changes in behavior. If you agree, continue with an assistant that has write access and reply with this message.

> Go ahead with the version and changes you just listed. Keep my notes and custom rules. If you find any new conflicts, stop and ask me first.

The assistant backs up your library and merges the approved changes in a separate copy.

- **Framework updates** usually affect `AGENTS.md`, the instructions in `rules/` and the main index `INDEX.md`.
- **Your data and settings** stay in place, including your profile, journal, tasks, attachments, personal indexes, permissions, calendars and reminders. If records need to move, the assistant explains the migration and waits for your approval.

Once all records and links pass verification, the assistant saves the changes and the new version number to your designated private library. It reads the result back and reports what changed and what it kept. If checks fail or only part of the upgrade was applied, it leaves the version number unchanged and lists what remains.

**Upgrade a shared library once.** Each assistant picks up the new rules the next time it reads them from that library. If an assistant only has an imported copy, import the updated library again.

## Help

### Start with a local copy of the template

If your assistant can’t open the public link, ask it to help you connect GitHub. For local use, [download the blank template](https://github.com/EricFeng9/Who-am-I-Public/archive/refs/heads/main.zip), unzip it and open that folder in your assistant. Replace the URL in the [setup message](#quick-start) with “the template folder I just opened” and send it again. Choose a separate private folder for your notes.

### Create a private GitHub repository

[Create a repository](https://github.com/new) in your own account and select **Private**. Send the address to your assistant. Ask it to verify that the repository is empty and the permissions match your choices before continuing.

### Make your library available in future chats

Some platforms can remember the library’s location. Ask, “Can you find this library in a new chat? Show me any settings you’d need to change first.” If the platform supports persistent instructions, review them before approving. Open a new chat without pasting the address. Ask about something only your notes contain and request the original note.

### Set and turn off reminders

Recording a time, tracking a task, syncing a calendar and sending a notification are separate choices. Your assistant can store a time in the record’s `schedule` field even without a calendar. Notifications after the chat ends require an authorized calendar or automation tool.

If you say “Remind me at 9 tomorrow morning to check whether the movers confirmed,” the assistant checks for an existing reminder first. After setting one, it verifies the time and notification method with the tool and saves the calendar event ID (`calendar`) or automation ID (`automations`) in the booking note.

If the movers confirm tonight, tell your assistant. It marks the task complete, checks for related reminders and turns them off. If it lacks permission to turn one off, it should tell you that the booking is confirmed but tomorrow’s reminder may still go off.
