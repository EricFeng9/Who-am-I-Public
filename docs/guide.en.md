# Who-am-I user guide

[Home](../README.en.md) · [Get started](../README.en.md#get-started) · [Switch assistants](../README.en.md#existing-library) · [简体中文](guide.md)

[Storage](#storage) · [Link problems](#link-problems) · [Private repository](#private-repository) · [Automatic access](#automatic-access) · [Everyday uses](#everyday-uses) · [Optional connections](#optional-connections) · [Troubleshooting](#troubleshooting)

## Storage

If your assistant asks where to save your notes after the [setup message](../README.en.md#get-started), pick one of these replies.

**On several devices**

> This is my first time. I want a private repository in my GitHub account. Show me where the files will go and what rules you’ll use. Wait for my approval before creating it. Walk me through any clicks I need to make.

**On this computer**

> This is my first time. I want to keep the files on this computer. Show me the exact folder and the rules first. Wait for my approval before creating anything.

A private GitHub repository is like an online folder with access you control. For local use, choose a folder you don’t share. A network drive works too if your assistants can reach it.

Keep the address you get back. Look for `AGENTS.md` and `INDEX.md` there. The public project `Who-am-I-Public` only supplies the blank template.

## Link problems

**On a computer**, [download the template](https://github.com/EricFeng9/Who-am-I-Public/archive/refs/heads/main.zip) and unzip it into a new private folder. Open the folder containing `AGENTS.md` in your assistant. Then send this message.

> I’ve unzipped the blank template into this private folder. Read AGENTS.md and rules/onboarding.md here. Tell me how you’ll use this folder and wait for my approval.

If your assistant can’t run commands, ask it to use only the file tools in the current folder and tell you what it couldn’t do.

**On the web**, your assistant usually can’t open a path on your computer. Try “Can you connect to GitHub? Walk me through granting access to just my library.” An uploaded copy only shows the contents at the time of upload.

## Private repository

If your assistant needs you to create the repository yourself, follow these steps.

1. Sign in to GitHub, open [New repository](https://github.com/new) and choose your own account under **Owner**.
2. Enter a **Repository name**, such as `who-am-i`. Choose **Private**. Leave out the README and other files for now.
3. Click **Create repository**. Check for **Private** next to the name and send your assistant the page address. [GitHub’s illustrated instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
4. Ask your assistant to verify the location and explain what it will add. Review the plan before approving it. Limit access to this repository where possible. Keep passwords, verification codes and access tokens out of chats.

## Automatic access

If you have to send the address in every new chat, try asking your assistant about saved instructions.

> Can you find my library automatically when we talk about my life? Show me what you’d add, where you’d put it and which chats it would affect. Keep my existing settings and wait for my approval. If I need to do it myself, show me where to click and what to paste.

After setup, open a fresh chat without the address. Ask about something only your library contains and ask for the source. If the assistant still needs the address, keep a message you can reuse.

> Write a read-only instruction for another AI. Fill in the location of my library. Leave out the book title and other personal details.

## Everyday uses

| Goal | What to say |
| --- | --- |
| Share an update | I volunteer at the library. Lately I’ve been helping kids find picture books. |
| Look back | What made me proud this month? Show me what I said at the time. |
| Track a task | Keep my submission on my list until the editor replies. No reminders. |
| Check and correct a note | I stopped volunteering last month. Show me the source, update my status and keep the earlier experience. |
| Pick up with another AI | Where did we leave off in my interview practice? Ask the next question. |

You can start with one question at a time. If you want to use an earlier conversation, choose which one and review a draft before saving it. Sensitive information and long-term preferences need separate approval.

### Book club

In the chat where you [saved your book title](../README.en.md#get-started), send this.

> I’m presenting the book I’m reading at next week’s book club. I have five minutes, and I mostly want to talk about why I chose it. Save that so we can pick it up next time.

Once it’s saved, [connect the same library](../README.en.md#existing-library) to another assistant and ask this question.

> Let’s pick up my book club prep. How should I divide up my time?

Antigravity found the title, time limit and focus in the note Codex saved. It suggested spending half of the five minutes on why you chose the book.

## Optional connections

Describe what you want to do. If a tool needs additional access, your assistant should ask first. Some platforms call these tools connectors or MCP servers.

| Feature | What to say | How to check |
| --- | --- | --- |
| Device sync | I’d like to use this library on my phone too. | Open the most recent note on your phone. |
| Calendar | Add Friday’s interview to my calendar from 3 to 4 pm. | Check the time and time zone on the calendar. |
| Reminders | Remind me once, half an hour before the interview. | Verify the alert time and delivery method. |
| Cloud files | Save this portfolio to my private drive and link it to the interview note. | Open the original from the note. |
| Email | Check for the editor’s reply and close the task if it arrived. Don’t reply for me. | Check the email and task status. Recurring checks need separate approval. |

## Troubleshooting

**Your assistant said it saved a note but you can’t see it?** Ask “Which file did you save it in? Please reopen it and show me the exact text and the location.” Read access lets the assistant answer questions. Saving updates requires write access.

**The new assistant can’t find an old note?** Check that both assistants have the same address. Open the original local folder and keep its exact capitalization. For GitHub, check permissions and the latest online version.

**Want to edit a line yourself?** Open `events/profile.md` in your own library. Add a line under education and work (`教育与工作`), save it, then ask your assistant to reread it. Keep the file name and identifier intact so existing links still work.

**Want to keep something private?** Say “Keep this chat out of my library.” This applies to Who-am-I. Your platform manages chat history separately. Even for local files, your AI service processes what it reads. To share only one document, give it just that document.

**Moving or disconnecting?** Back up the folder and copy it to your new private location. Check that a recent entry opens there before updating your assistants’ saved addresses. To disconnect one assistant, revoke access and remove the instructions you added.

[Read-only check](../rules/checkup.md) · [Upgrades](../rules/upgrade.md) · [Privacy](../rules/privacy.md)
