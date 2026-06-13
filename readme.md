# Claude Code Persistent Context Workflow

## One-Time Setup

Paste the **Bootstrap Prompt** into Claude Code.

This creates:

```text
ai-context/
├── AGENT.md
├── architecture.md
├── decisions.md
├── worklog.md
└── handoff.md
```

These files become the project's permanent memory.

---

## Starting a New Session

Paste:

```text
Read all files in ai-context and reconstruct project state.

Summarize:
- Architecture
- Current progress
- Outstanding tasks
- Next recommended action

Wait for instructions.
```

---

## During Development

Before assigning work:

```text
Read ai-context files first.

Implement the requested task.

After completion update:
- worklog.md
- handoff.md

If architecture changed update architecture.md.

If technical decisions were made update decisions.md.
```

---

## Every 30–60 Minutes

Create a checkpoint:

```text
Update worklog.md and handoff.md with:
- Completed work
- Current status
- Remaining tasks
- Known issues
- Next actions
```

---

## Before Closing Claude Code

Paste:

```text
Prepare a complete handoff.

Update handoff.md with:
- What was completed
- Current state
- Files modified
- Open issues
- Remaining tasks
- Exact next step
```

---

## If the Session Dies

Start a new session and paste:

```text
Read all files in ai-context.

Reconstruct:
- Current architecture
- Previous progress
- Remaining work

Continue from the last known state.
```

---

## Rule

Never rely on chat history.

Always treat:

* AGENT.md → Project Memory
* architecture.md → System Design
* decisions.md → Technical Decisions
* worklog.md → Current Progress
* handoff.md → Session Recovery

as the source of truth.
