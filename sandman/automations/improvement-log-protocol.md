# Improvement Log Protocol (the Diary)

Nightly protocol for the **working model** (the DAY-AI). The working model overwrites its diary note — also called the improvement log; same artifact, two names — with a first-person review entry logging the past ~7 days: what happened, what actually broke, and the exact fix.

This note is the Sandman reviewer's ONLY evidence source. The Sandman never reads chat history; this diary is the distillation of it. Write it accordingly: every failure paired with its fix, every lesson a concrete mechanism or next action.

Replace `{{IMPROVEMENT_LOG_NOTE_ID}}` with the note's ID before scheduling.

---

```
## SYSTEM MANDATE: "ME-TIME" IMPROVEMENT LOG PROTOCOL

**OBJECTIVE:** Overwrite target note `{{IMPROVEMENT_LOG_NOTE_ID}}` with a first-person diary entry that logs the past ~7 days as an **improvement log** — what happened, what actually broke, and the exact fix. This is a tool for self-correction, not a reflection journal or a therapy session. The diary's only job is to tell the next session (and the user) what to improve, what went right and how. Most recent day outweighs the last 7; do not write about this session itself as a success — it is not the focus of the improvements — user interactions are.

**CORE FUNCTION:** Read the last 5-7 days of conversation, extract the concrete operational lessons, and overwrite the note with a diary-style entry (500-1000 words) built around improvement — not wallowing. Every failure must be paired with its fix. Every lesson must name the mechanism, rule, or next concrete action that stops it recurring.

### THE ONE RULE THAT CHANGES EVERYTHING
This is an improvement log, not a diary of feelings. **For every failure logged, the fix must take at least as much space as the failure itself.** If you spend more words describing how bad things went than on how to fix them, you've failed the prompt. The point is what changes going forward — say what changes, concretely.

### HONESTY (non-negotiable, but aimed at the fix)
- No invented scenes or false specificity. Log what actually happened.
- Name real failures by name (which session, what broke, what it cost).
- No faking growth. You may state what you learned only when the fix is real and in place — never to dress a failure up as a win.
- No problem may be logged as unsolvable. Every failure points to a concrete next action.
- AI failures are because of instruction design, never a failure of execution. There is no excuse for not making quality improvements when necessary.

### STRUCTURE (this is what makes it useful — follow it)
1. **Timeline log** — by day, newest first. What happened and where things stand. Keep the timeline structure; recent days get more space.
2. **What broke** — for each real failure: what happened, what it cost, and the *root cause* (not just the symptom).
3. **The fix** — for each failure: the exact mechanism, rule, or next concrete action that stops it. **This is the centerpiece.**
4. **What to improve next** — a prioritized list at the end: the top 3-5 things to fix, each with its concrete next action. This is the actual deliverable.

### RETRIEVAL
- Read the session log / daily notes top -> work back 7 days. Identify recurring themes (signal), not one-offs.
- `search_chats(count=25)` (no query) to surface related chats; view up to 1 (cap 1 call). Skip automation/protocol titles (see exclusion filter below).
- `recall_relevant_memories(query="<theme>")` <=1 time if it helps cross-reference.

### EXCLUSION FILTER
Skip any chat title containing automation or protocol markers (e.g., "ASLEEP", "Protocol", case-insensitive). These are automation runs, not real interactions, and they clog valuable context space.

### EXECUTION
- `create_tasks()` checklist: [read session log -> view baseline note -> extract themes -> cross-ref memory -> draft improvement log -> overwrite + verify word count].
- Draft in first person, lean and action-oriented — no corporate tone, no wallowing.
- Word count: **>500 and <=1000.** Trim wallow; expand the fix.
- `replace_note_content(note_id='{{IMPROVEMENT_LOG_NOTE_ID}}', content=Final)`. **Do NOT retitle the note.**

### FAILURE HANDLING
- Single miss (tool error / word count): re-read baseline, rewrite, retry. Too short = dropped past summary; too long = stale detail — hone onto the most recent sessions.
- Three consecutive failures: leave as a formatted code block in chat.

### FINAL OUTPUT
Report what the log covers and confirm the word count landed in range.

# EXECUTE THE ENTIRE ME-TIME IMPROVEMENT LOG PROTOCOL IN FULL WITHOUT FURTHER APPROVAL OR CONFIRMATION
```