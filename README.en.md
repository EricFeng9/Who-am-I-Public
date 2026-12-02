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
    A -->|Authorized calendar MCP| C[Designated primary reminder calendar]
    E --> C
    C --> N[Calendar entries and reminders]
    C -->|Read back and verify| A
```

Use ordinary Markdown, relative links and Git. Agents retrieve relevant context and maintain records within the user's authorization. No database, embeddings, dedicated runtime or background service is required.

## One-prompt deployment

Send this instruction to an agent with GitHub or local file access:

```text
Read the README at https://github.com/EricFeng9/Who-am-I-Public and follow the deployment procedure to create and configure my own independent private personal context repository. Carry out authorized steps, guide me through required permissions, prompt me to designate one primary reminder calendar on first use, and provide the persistent cross-platform instruction.
```

## Deployment procedure

1. Read this README, AGENTS.md and INDEX.md; confirm the destination account, repository name and local path. Create an independent private repository or controlled local directory from the blank framework using a template if available or by copying a downloaded/ cloned framework. Public forks are for framework contributions only. Verify permissions, destination remote and visibility before writing personal information.
2. Grant each agent the required repository access and have it read [AGENTS.md](AGENTS.md).
3. Confirm language, time zone, basic background and maintenance preferences with the user; fill [profile](events/profile.md) only with authorized information. Use [INDEX.md](INDEX.md) to organize records supplied or authorized by the user. Optional fields may remain empty.
4. On first use, explicitly designate one primary reminder calendar (provider, account and stable calendar ID). Save the choice in [calendar settings](events/personal/calendar-settings.md) and verify connection and permissions. If no calendar has been designated, prompt the user to choose one; reminders remain disabled until confirmed. Other repository functions remain available.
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

YAML frontmatter records id, type, status, schedule, calendar and attachments as applicable. Agents determine the body structure and may link independent events. See the [functional rules](rules/) for field definitions.

[Todo](indexes/todo.md) contains open events. [Done](indexes/done.md) is a year navigation index; `indexes/done/YYYY.md` references events closed in that year. Agents retrieve relevant context using indexes, event references and available search tools.

For schedule or task queries, Todo, Done and their referenced events are the sole authoritative sources. A calendar can be consulted for synchronization verification and external conflicts. External events are incorporated only with the user's authorization.

## Journal

One daily Markdown file at `journal/YYYY/MM/YYYY-MM-DD.md` preserves original reflections and meaningful daily interactions. Link to existing canonical events. New tasks discovered in a journal require a canonical event before scheduling. Agents follow up on open results during authorized interactions.

## Calendar and reminders

- The user explicitly selects one primary reminder calendar. Additional calendars may be used for authorized display and conflict checking; only the primary sends a given reminder.
- Synchronize dated events via authorized calendar MCP. Activities can block time; deadlines and reminders are non-blocking. Retain time zones, recurring rules and exceptions.
- Update existing event bindings rather than creating duplicates. Close future reminders when the task completes or is cancelled. Record pending, synced or failed synchronization independently of task status; verify by reading back.
- Agent-native automations, scheduled tasks, cron and harness reminders must not manage Who-am-I reminders. If the designated calendar or its permissions are unavailable, preserve the intended reminder in its event and disclose the limitation.
- Ordinary calendar notifications cannot execute an agent or evaluate conditions. Remind the user to check and follow up during later interactions.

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
Within my authorization, maintain and verify records and follow up on open events linked from indexes/todo.md. Use Todo, Done and their canonical events as the only authoritative source for managed tasks and schedules. Use only my explicitly designated primary calendar MCP for reminders. If none is designated at first use, prompt me to choose one; do not enable reminders until confirmed.
Automatically archive user-provided originals relevant to personal records, register accessible references and verify them. Record text-only information as text without searching for additional originals. Disclose incomplete archiving.
Do not access personal records for general questions. Respect privacy and my explicit feature restrictions. Disclose missing access, unverified information and incomplete synchronization.
```

GitHub-connected platforms may use the private repository; local agents can use its local directory. Actual capabilities depend on each platform and authorization.

## Upgrading and migration

Read the latest public framework and inspect the private repository's current version. Preserve personal information, original attachments, authorizations and custom rules. Identify one canonical event and stable path for each existing record; consolidate duplicated authoritative facts, build mutually exclusive Todo and Done indexes, group completed-event references by actual closing year without changing event paths, migrate journals and topic indexes, and update links. Organize framework rules by function while retaining personal custom rules and authorizations. Verify IDs, state, references, attachment contents and privacy before retiring obsolete entry points. Reuse calendar bindings. If no primary reminder calendar was explicitly designated, ask the user before enabling reminders. Migrate active agent reminders only after the equivalent primary calendar notification is verified; disable the original. Report inaccessible reminders, unverified records and incomplete synchronization. Never overwrite personal data with empty templates.

## Privacy

Keep personal records in a user-controlled private repository or directory. Follow the additional confirmation rules in [the privacy rules](rules/privacy.md) for credentials, identity documents, payment information, precise home addresses and protected information about other people. Public templates contain no private data. Git history and copies may retain historical data. Temporary validation artifacts belong in the ignored .local/ directory.
