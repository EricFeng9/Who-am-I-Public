<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong> · <a href="#quick-start">Quick start</a> · <a href="#upgrade-your-library">Upgrades</a></p>
<p align="center"><strong>Switch personal agents without introducing yourself all over again.</strong></p>

A personal agent can help you more when it knows your preferences, your plans and what you’ve already done. **That context should be yours to keep.**

Who-am-I is a lightweight framework for building and maintaining your own personal context repository. Connect the agents you use to the same repository. As you chat, each one saves what’s worth remembering. Whatever agent you use next, it gets to know you through the same notes.

## Everyday examples

### 1. Pick up a conversation in another app

You tell one agent that a dinner guest is vegetarian and another avoids spicy food. Later, you ask a different agent, “What should I cook for my guests on Saturday?” It suggests a mild menu with two vegetarian dishes.

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/en/small-01-cross-ai-dinner.gif">
  <img alt="One agent saves the guests’ dietary restrictions. Another suggests mild dishes including tofu with mushrooms and garlic greens in a new chat." src="assets/demos/en/01-cross-ai-dinner.gif">
</picture>

### 2. Keep a moving checklist up to date

One agent starts a moving checklist. A few days later, you tell another agent you bought boxes and canceled your internet service. It checks off both items on the same list. All that’s left is to book the movers.

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/en/small-02-progress-moving.gif">
  <img alt="Two agents share a moving checklist. The second checks off buying boxes and canceling internet service. Only booking the movers remains." src="assets/demos/en/02-progress-moving.gif">
</picture>

### 3. Edit a note yourself

You open the note about Mom’s birthday and change her gift from tea to sneakers. When you ask an agent to write the card, it mentions her daily walks in her new shoes without you having to say what you bought.

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/en/small-03-edit-yourself-gift.gif">
  <img alt="You change tea to sneakers in the birthday note. Your agent mentions the new shoes in the card without needing a hint." src="assets/demos/en/03-edit-yourself-gift.gif">
</picture>

<p align="center">⭐ If you find Who-am-I useful, give it a <strong>Star</strong> on GitHub.</p>

## Quick start

### 1. Set up your repository

Send this message to an agent that can read and write files or GitHub repositories.

```text
Use AGENTS.md here to set up my personal context repository.
Name it who-am-ai.
https://github.com/EricFeng9/Who-am-I-Public
```

We recommend using your own **private GitHub repository** so different devices and agents can access the same notes. Your agent will give you the repository URL or folder path once it’s ready.

### 2. Connect your agent

**If this agent just created the repository**, follow its prompts to finish setup.

**To connect a new agent**, fill in your own repository address below and send it this message.

```text
Follow AGENTS.md in my existing Who-am-I repository to connect it.
<your private repository URL or local folder path>
Help me save instructions so new chats can find it.
```

To let new chats find your repository, follow your agent’s instructions to add this line to your **custom instructions, system prompt or workspace rules**. If the agent can add it for you, it will ask first. If you paste it yourself, replace the placeholder with your repository URL or folder path.

```text
My Who-am-I repository is at <private repository URL or path>. For personal context, follow AGENTS.md and INDEX.md there to find the original notes. Update them within my permissions and tell me what changed.
```

### 3. Save your first note

Tell your agent something you’d like it to remember. It will tell you what it saved and where.

Start a new chat or switch to another agent connected to the same repository. Ask about what you shared and see if it can pick up where you left off.

## Supported agents and features

**Core features** work with file access alone. An agent that can read and write files can keep your profile up to date, record what’s happening in your life, write journal entries and manage your to-do list.

**Optional features** depend on the agent. Ask it to put dinner on your calendar or remind you to shop after work. It can walk you through connecting the tools it needs, such as a calendar connector or an MCP server.

Here’s what I’ve used with my accounts and settings. ✅ Available　⚙️ Requires setup　❌ Unavailable

| Assistant | Read notes | Write notes | GitHub read/write | Calendar | Reminders | Cloud storage | Email |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT web | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| ChatGPT (Codex) desktop | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini web (imported snapshot only) | ✅ | ✅ | ❌ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |

## Library design

### Your personal context repository

You might spend half an hour planning dinner. The context another agent needs could fit in one short note.

> Saturday dinner at home for five, including me. One guest is vegetarian and one avoids spicy food. Home at six, aiming to serve dinner at seven.

**Your agent pulls the details together as you chat. Who-am-I gives agents a common folder structure and rules for reading and writing notes.** That’s how one agent knows where to find a note another agent wrote and how to update it.

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/en/small-architecture.svg">
  <img width="100%" src="assets/diagrams/en/architecture.svg" alt="Two agents share a private library that you can read and edit. It holds rules, indexes, event records, a journal and files.">
</picture>

The repository is a private library of Markdown files. You can edit the notes in any text editor or let your agents maintain them. Each agent starts with `AGENTS.md` to learn your preferences and follows the instructions in `rules/` for the task at hand.

### Event records

Today you add “book movers” to your to-do list. Tomorrow you send a request. The next day the movers confirm. Even if you use a different agent each day, all three conversations are about the same booking.

**An event record is the single note your agents keep updating as that booking progresses.**

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/en/small-meta-event.svg">
  <img width="100%" src="assets/diagrams/en/meta-event.svg" alt="The moving plan, to-do list and journal link to events/moving-truck.md. The task has ID moving-truck and status waiting until the movers confirm.">
</picture>

Your moving plan, to-do list and journal can all mention the booking. Each links to `events/moving-truck.md`. Tell any agent the movers confirmed, and it updates that one record. The next agent to open it sees the latest news.

Buying boxes, canceling internet service and booking movers can each be finished separately, so each gets its own record with a unique ID (`id`). The same approach works for experiences, decisions, projects and your personal profile.

### From a note to a task

“I’m moving this month” goes in your notes. Ask your agent to track the moving truck and it adds that task to your to-do list. If your agent thinks something is worth following up on, it will ask you first.

| What you tell your agent | Booking status | Where it appears |
| --- | --- | --- |
| Add booking a moving truck to my to-do list. | `pending` | Todo |
| I requested a moving truck. I’m waiting for the driver to confirm. | `waiting` | Todo |
| The movers confirmed. We’re booked. | `completed` | Done |

Both Todo and Done link to the original record. When the movers confirm, the link moves to this year’s Done list. The full history stays in the note.

### Finding the original note

After a few years, your repository might hold thousands of notes. When you ask what to cook on Saturday, your agent starts at `INDEX.md`, opens the experiences index and follows the “Dinner with friends” link to your plans.

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/en/small-lookup.svg">
  <img width="100%" src="assets/diagrams/en/lookup.svg" alt="Your agent follows INDEX.md to indexes/experiences.md and opens events/dinner.md to check the dinner guests’ dietary restrictions.">
</picture>

Ask what’s left to do before the move and your agent checks your to-do list. Ask how you felt on moving day and it opens that day’s journal entry. **The index points to the right note. The note holds the details.**

### Manual edits and syncing

If you decide to give Mom sneakers instead of tea, edit the birthday note yourself. Every agent connected to the repository sees the change the next time it reads that note.

Agents on one computer can share a folder. Across devices, sync your edits to the same private GitHub repository or network drive (NAS).

## Privacy and permissions

**You control the repository.** You choose which agents can edit your notes and which can only read them. The platform behind each agent can process the information it reads.

You can say “Keep this chat out of my repository” or “Always ask before writing a journal entry.” Your agent asks before saving sensitive information or changing long-term preferences or rules.

## Upgrade your library

When a new version comes out, send this to any agent that can read and write your repository. You only need to upgrade a shared repository once.

```text
Upgrade my personal context repository to the latest version
using rules/upgrade.md in this template.
https://github.com/EricFeng9/Who-am-I-Public
```

Your agent shows you what will change. Once you approve, it backs up and upgrades the repository, keeping your notes and custom rules.

## Help

| To do this | Try saying |
| --- | --- |
| Create your first profile | Draft a profile using only facts I’ve shared. Show it to me first. |
| Look back on the month | Look through this month’s journal. What’s been keeping me busy? |
| Set a reminder | Remind me to buy groceries at 5 p.m. on Saturday. |
| Cancel a reminder | I’ve done the shopping. Cancel the reminder. |

## Q&A

In ChatGPT, open **Plugins** in the sidebar and use **Search plugins** to find the service you want. Connect just the ones you need.

<picture>
  <source media="(max-width: 680px)" srcset="assets/faq/small-chatgpt-plugins.png">
  <img width="100%" src="assets/faq/chatgpt-plugins.png" alt="Plugins in the ChatGPT sidebar and three entries in the directory. 1 GitHub, 2 Gmail, 3 Google Calendar.">
</picture>

The first time, click **+** next to the plugin or **Install plugin** on its page. Select **Connect** when prompted, sign in and review the permissions. If you see **…** as shown above, open the plugin details to check which account is connected.

**1. How do I connect GitHub?**

Select **GitHub**. On the GitHub authorization page, select only your private repository. The default name is `who-am-ai`. If you haven’t created it yet, follow step 1 of Quick start, then select it in the plugin’s repository settings.

Send this in ChatGPT. If you chose a different repository name, use it below.

```text
Read the VERSION file in my private GitHub repository who-am-ai.
Tell me the version and include a link to the file.
```

Open the link and check the repository name and version. If this chat has read-only access, you can use Codex with write access to save new notes.

**2. How do I connect my email?**

For Gmail, select **Gmail** and sign in with the Google account you use for email. For Outlook, select **Outlook Email**.

Try finding a message you know you received. Replace “interview” with a word from its subject line.

```text
Find the latest email with “interview” in the subject.
Tell me only the sender and date.
```

**3. How do I connect my calendar?**

Select **Google Calendar** and sign in with the Google account you use on your phone. In a chat that already has access to Who-am-I, choose where you want new events to go.

```text
List the Google calendars I can add events to.
Let me choose one as my main calendar for Who-am-I.
Only sync plans I explicitly ask you to add to my calendar.
```

Once you’ve confirmed your choice, try a real event. For example, “Add tomorrow’s lab meeting to my calendar from 3 to 4 pm.” Open your phone’s calendar and check that the meeting appears at the right time.

**On Android**, you can use the Google Calendar app. If the event is missing, check that you’re using the same account, then tap **☰** at the top left and check the box next to the calendar you chose.
