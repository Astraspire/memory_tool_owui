# Sandman

A ready-to-use reviewer-model configuration for the self-refinement loop this repo enables. "Sandman" is the reviewer: a second AI profile with no working-model context whose only inputs are the working model's diary note and the memory store. It revises the working model's injected directive note and keeps the memory store clean.

This folder contains everything needed to recreate the loop:

```
sandman/
├── README.md                                # This file — how to set the whole loop up
├── system-prompt.md                         # The Sandman reviewer system prompt (paste into a model profile)
└── automations/
    ├── improvement-log-protocol.md          # Nightly: working model writes its diary/improvement-log note
    ├── directive-revision-protocol.md       # Nightly (PRIMARY): Sandman revises the agent-directives note
    ├── philosophy-revision-protocol.md      # Nightly (secondary option): Sandman revises a philosophical-values note
    └── memory-cleanup-protocol.md           # Nightly: Sandman deduplicates and cleans the memory store
```

## The division of labor (the key idea)

**The working model reads chat history. The Sandman never does.**

- The **working model** (your main assistant) has full system context and chat-history access. On schedule it runs the **improvement-log protocol**: it reads recent chats and overwrites its diary note (also called the improvement log — same thing) with a first-person review entry: timeline, what broke, the exact fix for each failure, and a prioritized "what to improve next" list.
- The **Sandman** (a separate, lighter profile whose only system context is the Sandman prompt) never searches chats. Its evidence is the diary note the working model just wrote, cross-referenced against the memory store. It runs one revision protocol (see below) and the memory-cleanup protocol.
- The **note-injection filter** (in `note-injection-filter/`) injects the revised note into the working model's system prompt at the start of every chat. Filters are Open WebUI [functions](https://docs.openwebui.com/features/functions) — import the export via **Settings > Functions > Import JSON**.

The result: every night the working model's operating directives are re-tuned against a distilled record of what actually happened — with no terminal, no external cron, and no human in the loop except the initial setup.

The scheduling itself is deliberately left to the user: any scheduler works — an Open WebUI task with a prompt action, a cron job, or a manual trigger. The protocols are written to be pasted straight into whatever mechanism you choose.

## Choosing a revision protocol

Pick ONE of these for the nightly revision run:

| Protocol | Note content | Best for |
|---|---|---|
| `directive-revision-protocol.md` (**primary**) | Agent-operations directives: which tools/skills to reach for and when, which behaviors and standards work, which methods failed and what replaced them | Working agents that do real tasks |
| `philosophy-revision-protocol.md` (secondary) | Broad philosophical values, stated as mandates | Companion/chatbot use |

Both read the same two inputs: the diary note and the memory store. Both rewrite one note, 400-1200 words.

## Setup

### 1. Create the two Notes

In Open WebUI, create two Notes:

| Note | Suggested title | Contents |
|---|---|---|
| Diary (improvement log) | `Improvement Log` | Empty (the working model overwrites it nightly) |
| Directive note | `Agent Directives` (or `Core Principles` for the philosophy option) | A starter set — seed it from your standing instructions (400-1200 words) |

Copy each note's ID (from its URL or info panel). You will need both IDs below. There is no third note: the diary is the only evidence artifact the Sandman consumes.

### 2. Configure the working model

- Give it the **Memory Write**, **Memory Recall**, and **Memory Audit** tools (from this repo) plus chat-history access (`search_chats`, `view_chat`).
- Paste the **improvement-log protocol** (`automations/improvement-log-protocol.md`) where it will be invoked nightly — as a scheduled task prompt, a saved prompt, or a manual command. Replace `{{IMPROVEMENT_LOG_NOTE_ID}}` with your note ID.
- Point the **note-injection filter** (from `note-injection-filter/`) at the directive note's ID in its UserValves.

### 3. Create the Sandman reviewer profile

- Create a new model/profile in Open WebUI. Its ONLY system context is `system-prompt.md` — no working-model system prompt, no chat-history habit. The decoupling is the point.
- Replace `{{USER_NAME}}` in the prompt or remove that line.
- Tool access — note what is deliberately absent:
  - Note viewing (`view_note`) for the diary and directive notes — part of Open WebUI's built-in [Notes tool category](https://docs.openwebui.com/features/notes).
  - The **Memory Recall** tool (read-only cross-referencing) plus, for the cleanup protocol, the memory mutation tools (`update_fact`, `save_key_fact`, `batch_delete_memories` or equivalents in your setup).
  - **NOT** `search_chats` / `view_chat` — the Sandman does not read chat history. The diary already contains what happened.
- Paste your chosen revision protocol (`directive-revision-protocol.md` or `philosophy-revision-protocol.md`) and the **memory-cleanup protocol** (`memory-cleanup-protocol.md`) as its nightly task prompts. Replace the note-ID placeholders.

### 4. Schedule the nightly runs

Order matters: diary first, revision second.

- Example cadence: improvement log at 02:00, directive revision at 03:00, memory cleanup at 03:30.
- Any scheduler works. In Open WebUI, an automation with a prompt action sending the protocol text is the zero-setup option (see the [API quickstart](https://docs.openwebui.com/reference/api) if you want to trigger it from outside); a cron job calling the API works the same way.

### 5. Notes on customization

- The protocols are written generically: no personal names, no specific model names, no gendered references.
- Tool names in the protocols (`replace_note_content`, `recall_and_rerank_relevant_directives`, etc.) assume the tools available in your setup. If a tool is absent, the protocol says to skip that step — adjust as needed.
- The revision protocols' final-output string ("*yawn* Good morning, world!") is a completion signal so you can tell a run finished cleanly. Change it to whatever you like.
- This setup originally ran nightly as part of a personal system the author called the "Sandman functions." The name stuck; you can rename the reviewer profile whatever fits your setup.

## Open WebUI references

This whole setup runs on [Open WebUI](https://github.com/open-webui/open-webui). Relevant docs:

- **Functions** (the note-injection filter; import/export, UserValves): <https://docs.openwebui.com/features/functions>
- **Notes & note tools** (`view_note`, `replace_note_content`, Notes tool category): <https://docs.openwebui.com/features/notes>
- **API quickstart** (triggering the loop from outside Open WebUI): <https://docs.openwebui.com/reference/api>