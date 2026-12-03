# Who-am-I

[简体中文](README.md) | **English**

**Agent-first Personal Context Repository** — a blank public framework for user-controlled personal context.

```mermaid
flowchart TD
    U[User] --> A[Any authorized AI agent]
    A <--> E[events/ canonical event records]
    E --- I[Topic indexes, Todo, Done]
    J[journal/ daily entries] --> E
    E --- F[Original attachments or Drive references]
    A -->|Authorized calendar interface| C[Designated primary calendar]
    A --> S[Agent automation]
    S -->|Scheduled or conditional trigger| A
    C -->|Calendar view and notifications| U
    A -->|Proactive reports and reminders| U
    C -->|Read back and verify| A
```

Use ordinary Markdown, relative links and Git. Agents retrieve relevant context and maintain records within the user's authorization. No database, embeddings, dedicated runtime or background service is required.

## One-prompt deployment

Send this instruction to an agent with GitHub or local file access:

```text
Read the README at https://github.com/EricFeng9/Who-am-I-Public and follow the deployment procedure to create and configure my own independent private personal context repository. Carry out authorized steps, guide me through required permissions, prompt me to designate one primary calendar on first use, and provide the persistent cross-platform instruction.
```

## Deployment procedure

1. Read this README, AGENTS.md and INDEX.md; confirm the destination account, repository name and local path. Create an independent private repository or controlled local directory from the blank framework using a template if available or by copying a downloaded/ cloned framework. Public forks are for framework contributions only. Verify permissions, destination remote and visibility before writing personal information.
2. Grant each agent the required repository access and have it read [AGENTS.md](AGENTS.md).
3. Confirm language, time zone, basic background and maintenance preferences with the user; fill [profile](events/profile.md) only with authorized information. Use [INDEX.md](INDEX.md) to organize records supplied or authorized by the user. Optional fields may remain empty.
4. On first use, explicitly designate one primary calendar (provider, account and stable calendar ID). Save the choice in [calendar settings](events/personal/calendar-settings.md) and verify connection and permissions. If no calendar has been designated, prompt the user to choose one; retain pending calendar synchronization until confirmed. Other repository functions, including agent automation and reminders, remain available.
5. Configure the persistent instruction below. Verify repository access, relative links, writing authorization, visibility and any authorized writes. Deliver the repository address, configured instruction and remaining manual steps. Eligible, authorized features are enabled by default; the user may disable them temporarily or permanently.

## Information model

| Location | Responsibility |
| --- | --- |
| [events/](events/) | Canonical records for facts, identity, people, projects, experiences, decisions, knowledge and tasks |
| [journal/](journal/) | Daily personal reflections and event references |
| [indexes/](indexes/) and [INDEX.md](INDEX.md) | Navigation, topic indexes, Todo and Done |
| [documents/](documents/) | Original attachments |
| [AGENTS.md](AGENTS.md) and [rules/](rules/) | Core instructions and modular functional rules |

Each event has one canonical Markdown record, a stable ID and a stable path. Other events, journals and indexes reference it. Indexes contain names, keywords and links only, with no independent state, progress, dates or reminder data.

## Tasks and schedules

The Todo index references pending, scheduled, in_progress, waiting and recurring events; Done references completed, cancelled and terminated events. Each tracked event belongs to exactly one index. An event remains open while awaiting a final result. Change its status and index membership without moving the event file.

YAML frontmatter records id, type, status, schedule, calendar, automations and attachments as applicable. Agents determine the body structure and may link independent events. See the [functional rules](rules/) for field definitions.

[Todo](indexes/todo.md) contains open events. [Done](indexes/done.md) is a year navigation index; `indexes/done/YYYY.md` references events closed in that year. Agents retrieve relevant context using indexes, event references and available search tools.

For schedule or task queries, Todo, Done and their referenced events are the sole authoritative sources. A calendar can be consulted for synchronization verification and external conflicts. External events are incorporated only with the user's authorization.

## Journal

One daily Markdown file at `journal/YYYY/MM/YYYY-MM-DD.md` preserves original reflections and meaningful daily interactions. Link to existing canonical events. New tasks discovered in a journal require a canonical event before scheduling. Agents follow up on open results during authorized interactions or automation runs.

## Calendar and reminders

- The user explicitly selects one primary calendar as the common view of dated tasks and schedules. Additional calendars may be used for authorized display and conflict checking. If none is designated, prompt the user and retain pending calendar synchronization; other features remain available.
- Synchronize dated tasks and schedules through authorized calendar interfaces. Activities can block time; deadlines and reminders are non-blocking. Update existing bindings and retain time zones, recurrence and exceptions.

## Agent automation and reminders

- Agents may independently choose authorized automation, scheduled tasks, cron, harnesses, conditional triggers and notification mechanisms for proactive reporting, checks, reminders and record maintenance. Calendar notifications and agent reminders are available; by default each notification requirement has one actual delivery.
- Task-specific automations are bound to their canonical event through the optional automations field. General services may have independent canonical records for purpose, authorization, enabled state and bindings, outside the daily Todo index. They read current relevant events and indexes on each run. Agent execution times are not user schedules unless the user participates.
- Each task-related run must consult the latest canonical records and verify state and execution conditions. Skip completed tasks and disclose unavailable verification. Maintain related calendar entries, future notifications and task-specific automations as task state changes; general services continue independently.
- Git and external services are written independently. Record pending, synced or failed, verify by reading back, and handle unfinished operations in later authorized interactions or automation runs. Ordinary calendar notifications cannot dynamically check task state; clean them up promptly and disclose service limitations. See [automation and reminder rules](rules/automations.md).

## MCP and attachments

GitHub or local files provide the core. Discover authorized MCP connections and verify permissions. Google Drive and calendar MCP are independent.

**Original attachment archiving is enabled by default.** When user-provided images, screenshots, PDFs, Word documents or other files support a personal record, archive their originals as part of updating the event or journal, without requiring a separate request. Record text-only information as text; do not search for original materials the user has not provided. Respect explicit feature restrictions and privacy confirmation requirements.

By default, files no larger than 10 MB go to the private repository's `documents/` directory; larger files go to private Google Drive. If binary writes to GitHub are unavailable, an authorized private Drive may also hold smaller files. The owning event's `attachments` list records source, file metadata, storage location and accessible references. Remote records must use verified repository-relative paths or private Drive links accessible across authorized devices; device-only paths and temporary session links are not archived references.

Each attachment has an independent archive status (pending, verified, failed, awaiting_confirmation). Read back and verify saved originals, metadata, access permissions and references; check completeness and disclose unfinished archiving. Task completion is independent of attachment status. See the [attachment rules](rules/attachments.md) for the full workflow.

## Persistent cross-platform instruction

Replace YOUR_GITHUB_OWNER/YOUR_PRIVATE_REPOSITORY with your actual private repository or local path.

```text
My personal context, long-term memory and tasks are stored in the private GitHub repository YOUR_GITHUB_OWNER/YOUR_PRIVATE_REPOSITORY or its local copy.
For personal requests, read the root AGENTS.md, consult applicable functional rules, and retrieve relevant context through INDEX.md as needed.
Within my authorization, maintain and verify records and follow up on open events linked from indexes/todo.md. Use Todo, Done and their canonical events as the only authoritative source for managed tasks and schedules. Synchronize dated tasks and schedules to my designated primary calendar; prompt me to choose one if none is designated. Within my authorization, use automation, scheduled tasks, conditional triggers, proactive reporting and reminders. For every task-related run, consult the latest canonical events and relevant indexes to verify state and execution conditions. Maintain related calendar entries, notifications and automation bindings when state changes, avoiding duplicates and stale reminders. Disclose unavailable verification and preserve pending synchronization operations.
Automatically archive user-provided originals relevant to personal records, register accessible references and verify them. Record text-only information as text without searching for additional originals. Disclose incomplete archiving.
Do not access personal records for general questions. Respect privacy and my explicit feature restrictions. Disclose missing access, unverified information and incomplete synchronization.
```

GitHub-connected platforms may use the private repository; local agents can use its local directory. Actual capabilities depend on each platform and authorization.

## Upgrading and migration

Read the latest public framework and inspect the private repository's current version. Preserve personal information, original attachments, authorizations and custom rules. Identify one canonical event and stable path for each existing record; consolidate duplicated authoritative facts, build mutually exclusive Todo and Done indexes, group completed-event references by actual closing year without changing event paths, migrate journals and topic indexes, and update links. Organize framework rules by function while retaining personal custom rules and authorizations. Verify IDs, state, references, attachment contents and privacy before retiring obsolete entry points. Reuse existing calendar bindings. If no primary calendar was explicitly designated, prompt the user to choose one and retain pending calendar synchronization. Preserve valid authorized agent automations and reminders; verify existing bindings and handle duplicate or stale notifications according to current canonical task state and notification requirements. Other features remain available. Report inaccessible external bindings, unverified records and incomplete synchronization. Never overwrite personal data with empty templates.

## Privacy

Keep personal records in a user-controlled private repository or directory. Follow the additional confirmation rules in [the privacy rules](rules/privacy.md) for credentials, identity documents, payment information, precise home addresses and protected information about other people. Public templates contain no private data. Git history and copies may retain historical data. Temporary validation artifacts belong in the ignored .local/ directory.
