# memory_tool_owui

A three-tool memory system for Open WebUI plus a note-injection filter, built for small local models (4B/9B class) and self-hosted setups — and an experimental method to give almost any model a self-refinement loop without a terminal or external automation.

The tools work in tandem:

| Piece | File | What it does |
|---|---|---|
| **Memory Write** | `write/memory_write_tool.py` | Lets the model save, update, delete, and prune memories. Duplicate gates block near-duplicates before they are ever stored. |
| **Memory Recall** | `recall/memory_recall_tool.py` | Read-only recall at response time. Pulls the memories most relevant to the current message using semantic search plus Jaccard scoring, so the model personalizes without dumping its whole memory store into the prompt. |
| **Memory Audit** | `audit/memory_audit_tool.py` | Read-only inventory and structural quality analysis. Flags duplicates, fragments that should merge or split, stale memories, and multi-idea entries — every gate is user-configurable. |
| **Note Injection Filter** | `note-injection-filter/function-note_injection_filter.json` | An Open WebUI function filter that injects the full content of user-selected Notes into the system prompt. Closes the loop: a reviewer model writes a note, and that note gets injected into the working model's context. |

The scoring and gate design (cosine + Jaccard similarity) is the author's; the rest runs on Open WebUI's own infrastructure. Tested against Open WebUI v0.10.x.

---

## The loop this enables

On its own the three tools are a memory layer. Together with the note filter they close a **self-refinement loop** with no terminal and no external cron:

1. **A working model** uses **Memory Write** to log what happened in a session — decisions, lessons, open threads — the way an agent keeps a diary.
2. **A working-model reviewer run** (the same model, on schedule) reads recent chat history and overwrites its **diary note** (its improvement log) with a first-person review: what worked, what broke, the fix, what to improve next.
3. **A secondary reviewer model** (a separate, lighter profile that does *not* carry the working model's system context and never reads chat history) takes the diary note as its evidence and cross-references it against the memory store.
4. That reviewer rewrites a **directive note** (Open WebUI Notes — a real document, not a memory entry), and the **note-injection filter** injects it into the working model's system prompt on its next session.

The decoupling is the point: the review process (diary + notes + injection) is separate from the model that consumes the review, so a model's self-corrections are not polluted by the context it wrote. The `sandman/` folder ships the full reviewer configuration and its protocols; automations (schedule, cadence) are deliberately left to the user — Open WebUI's own scheduling or a cron job can drive them; nothing in this repo requires them.

This setup originally ran nightly as part of a personal system called the "Sandman functions." The repo keeps the tools, the injection path, and the ready-made reviewer config; the scheduling is yours to wire up.

The loop is especially useful for **small models** and for people **without a terminal set up**: it delivers a very similar self-refinement experience using only Open WebUI's own features.

---

## The three tools

All three are plain Python tool files. There is nothing to install: copy the file, paste it into Open WebUI, done.

### Memory Write — `write/memory_write_tool.py`

Mutation-only. Lets the model save new memories, update existing ones, delete them, and prune stale entries.

- **Duplicate gate:** new facts are checked against the most similar existing memories before saving. Jaccard similarity above `duplicate_threshold` (default 0.75) is blocked as a near-duplicate, so a chatty model cannot spam the store with rephrasings of the same fact.
- `duplicate_check_k` — how many similar memories are compared before saving.
- `recall_k` — how many semantically relevant memories are pulled for scoring.

### Memory Recall — `recall/memory_recall_tool.py`

Read-only. Called at response time to personalize.

- Retrieves candidate memories semantically (`recall_k`, default 8), then re-scores them locally with Jaccard similarity against the current message, so the strongest matches surface first.
- Optionally organizes results by memory category and detects teaching-style questions to adjust what it pulls.
- Never writes anything — it cannot modify the store.

### Memory Audit — `audit/memory_audit_tool.py`

Read-only inventory and structural quality analysis. Run it whenever you want the store cleaned up.

- Flags likely **duplicates** (`audit_duplicate_threshold`, Jaccard, default 0.15).
- Flags **fragments**: small memories whose meaningful tokens are almost entirely contained in a larger one (`fragment_containment_threshold`, default 0.9) — candidates to merge up or split apart.
- Flags **stale** memories by keyword (`audit_stale_keywords`), **underspecified** memories below a character minimum, and **multi-idea** entries above a clause-count threshold (`multi_idea_clause_threshold`, default 3).
- `max_memories_to_analyze` caps the run for performance (default 200).
- Every gate is a UserValve: set them per-user so the audit only flags what you actually consider a problem.

The audit output is meant to be read by you or by a reviewer model — it proposes merges/splits, it does not execute them.

---

## Setup

### Installing the tools

1. Open WebUI → **Admin Panel → Tools → Functions** (or **Functions** in newer builds). See the [tools documentation](https://docs.openwebui.com/features/tools/) and [functions documentation](https://docs.openwebui.com/features/functions).
2. Create a new **Tool**, paste the entire contents of the `.py` file, save.
3. Repeat for each of the three tools.
4. Attach the tools to a model or workspace the way you would any Open WebUI tool.

The tools talk to Open WebUI directly (direct imports of its memory models) when running inside the app. If direct imports are unavailable — for example, calling the tools through the API from outside the container — they automatically fall back to HTTP; fill in `api_key` and `base_url` in the tool-level Valves for that path only.

### Per-user settings (UserValves)

Each tool exposes its gates as UserValves, settable per-user from the tool's function page: duplicate thresholds, recall depth, audit gates, and a `user_name` used for personalized category detection. Defaults work; tune the duplicates and audit thresholds first.

### Importing the note-injection filter

The filter ships as `note-injection-filter/function-note_injection_filter.json` — a direct export from Open WebUI's function interface. There is no conversion step:

1. Open WebUI → **Admin Panel → Functions** → **Import Functions** and select the JSON file (the export format imports as-is). If your build only exposes a text editor, open the JSON, copy the `content` field's Python source into a new Filter function, and save — it is a standard Open WebUI filter.
2. Open the filter's **UserValves** and paste the ID(s) of the Note(s) you want injected (`note_id_1` … `note_id_5`).
3. The filter enforces note ownership: it only injects notes belonging to the requesting user, so pasting someone else's note ID does nothing.
4. Optional safety cap: `max_chars_per_note` truncates each injected note (0 = no limit). Notes are injected in full — Open WebUI does not chunk or retrieve Notes the way it does Knowledge.

Notes themselves are Open WebUI's built-in feature — see the [notes documentation](https://docs.openwebui.com/features/notes), including the built-in note tools (`view_note`, `replace_note_content`) used by the sandman protocols.

To get a note's ID: open the note in Open WebUI and copy it from the URL (or the note's info panel, depending on version).

### Wiring the loop (optional)

1. Create a reviewer profile/model with minimal system context.
2. Give it access to chat history and the **Memory Recall** tool (it needs read access, not write).
3. Have it write its review into a Note.
4. Point the note-injection filter's UserValves at that note's ID for the working model.
5. Schedule the review with an Open WebUI task or any scheduler you like — the repo deliberately includes no automation.

---

## Repository layout

```
memory_tool_owui/
├── write/
│   └── memory_write_tool.py          # save / update / delete / prune, with duplicate gates
├── recall/
│   └── memory_recall_tool.py         # read-only, response-time recall (cosine + Jaccard)
├── audit/
│   ├── memory_audit_tool.py          # read-only inventory: duplicates, fragments, stale, multi-idea
│   └── CHANGELOG.md
├── note-injection-filter/
│   └── function-note_injection_filter.json   # Open WebUI function export; injects Notes into the system prompt
└── sandman/
    ├── README.md                                # full loop setup guide
    ├── system-prompt.md                         # reviewer-model system prompt
    └── automations/
        ├── improvement-log-protocol.md          # working model writes its own improvement log
        ├── directive-revision-protocol.md       # reviewer revises the agent-directives note (primary)
        ├── philosophy-revision-protocol.md      # reviewer revises a philosophical-values note (secondary)
        └── memory-cleanup-protocol.md           # reviewer deduplicates and cleans the memory store
```

The `sandman/` folder contains a complete, ready-to-import reviewer configuration that closes the loop: nightly protocols (improvement log, directive revision — primary option, philosophy revision — secondary option, memory cleanup) plus the reviewer's system prompt. See `sandman/README.md` for setup.

## Compatibility and notes

- Built for Open WebUI v0.10.x; the tools degrade gracefully (HTTP fallback) if internal imports change between versions.
- The tools are per-user: every gate and every injected note is configured through UserValves, so one install serves multiple users safely.
- Design scope note: the scoring/gating design is the author's; implementation assistance and everything outside the tools belong to Open WebUI's infrastructure.

## Open WebUI references

Everything here runs on [Open WebUI](https://github.com/open-webui/open-webui) — credit where it's due:

- **Main repository:** <https://github.com/open-webui/open-webui>
- **Functions** (filters like the note-injection one; import/export, UserValves): <https://docs.openwebui.com/features/functions>
- **Tools:** <https://docs.openwebui.com/features/tools/>
- **Notes & note tools:** <https://docs.openwebui.com/features/notes>
- **API quickstart** (driving the loop from outside the app): <https://docs.openwebui.com/reference/api>
