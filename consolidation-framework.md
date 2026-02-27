# Nightly Consolidation Framework

## Purpose

Nightly consolidation is what turns raw activity into **usable long-term memory**.

Instead of leaving everything scattered across chat logs and ad‑hoc notes, a consolidation pass:
- Reviews the day’s events.
- Distills what actually matters.
- Updates long-lived project and knowledge files.
- Evolves behavioral rules as patterns emerge.

This is critical for any semi-autonomous system:
- The agent wakes up each day with **clean project state** and clear next actions.
- Important decisions and failures are **captured once**, not rediscovered repeatedly.
- Stable knowledge and tacit rules gradually accumulate, making the system smarter over time.

### Memory Layers

The `/life` structure separates different types of memory:

- **Daily logs (`/life/daily/YYYY-MM-DD.md`) – raw events**
  - What happened today: tasks, errors, notes.
  - High detail, noisy, chronological.

- **Projects (`/life/projects/*.md`) – persistent state**
  - For each initiative: objective, scope, status, decisions, next actions.
  - Should stay relatively compact and always reflect the current truth.

- **Knowledge (`/life/knowledge/*.md`) – stable truths**
  - Architecture, workflows, operational rules that remain valid over time.
  - Changes infrequently; updated when you learn something new that will still matter weeks later.

- **Tacit rules (`/life/tacit/*.md`) – behavioral patterns**
  - Communication preferences, risk boundaries, security assumptions, working style.
  - Evolves slowly as consistent patterns appear.

Nightly consolidation is the bridge from **daily logs → projects/knowledge/tacit**.

---

## Consolidation Logic

The nightly job runs once per day (e.g., 02:00 UTC) and performs a structured pass over the previous day’s log.

### 1. Identify the day that just ended (UTC)

1. Get current UTC date and time.
2. Compute `yesterday` as the day that just ended.
3. Construct the path:
   - `/home/claw/.openclaw/workspace/life/daily/YYYY-MM-DD.md`

If the daily file does not exist:
- Create it with a note like: "No daily log found for this date; nothing to consolidate." and exit.

### 2. Read the daily log

Open `/life/daily/YYYY-MM-DD.md` and parse key sections:
- `## Goals`
- `## Active Tasks`
- `## Decisions`
- `## Running Processes`
- `## Errors`
- `## Notes`

Treat this file as **read-only history** for that day. You may append a small "Consolidation" note at the end, but do not rewrite past content.

### 3. Extract key signals

From the daily log, extract:

- **Completed tasks**
  - Items clearly marked as done or no longer needed.
  - These should be reflected by updating project status or notes.

- **Ongoing tasks**
  - Items still in progress or carried over.
  - These belong in `Next Actions` of relevant project files.

- **Key decisions**
  - Choices that affect project direction, architecture, or operations.
  - These should be recorded under `Key Decisions` in project files, or in knowledge docs if they are system-level.

- **Recurring errors**
  - Errors that show up multiple days or multiple times in the same day.
  - These may indicate the need for a knowledge entry ("Known Issues") or tacit rule (e.g., "Avoid doing X without backup").

### 4. Update long-lived memory

Use the extracted signals to update:

#### 4.1 Project files (`/life/projects/*.md`)

For each relevant project:

- **Current Status**
  - Update to reflect the latest reality (what is done, what is in progress).

- **Key Decisions**
  - Append decisions from the daily log with date and short reasoning.

- **Next Actions**
  - Add ongoing tasks that should be worked on next.
  - Remove or mark tasks that have been completed.

Goal: a project file should always give a clear, up-to-date picture of where the project stands and what to do next.

#### 4.2 Knowledge files (`/life/knowledge/*.md`)

Only update knowledge when you have **stable learnings**:

- Architecture decisions that are unlikely to change tomorrow.
- Deployment procedures that have been tested and confirmed.
- Operational rules ("always run X before Y", "never deploy without Z").

Do **not** copy raw logs or transient tasks into knowledge. Instead, distill them into:
- New sections or bullet points in existing knowledge files, or
- New knowledge files for distinct topics.

#### 4.3 Tacit rules (`/life/tacit/*.md`)

Update tacit rules when you observe **repeated behavioral patterns**, such as:

- You repeatedly ask for concise answers with specific formatting.
- You consistently avoid certain risky actions without confirmation.
- You prefer certain tools or workflows.

Record these as:
- Communication preferences
- Risk boundaries
- Security assumptions
- Behavioral patterns that guide future decisions

Avoid updating tacit files for one-off events; wait for patterns.

---

## What NOT To Do

To keep memory clean and useful:

- **Do not copy the entire daily log into a project file.**
  - Project files should stay focused and high-signal.

- **Do not treat transient tasks as stable knowledge.**
  - Tasks like "fix bug X" belong in daily logs and project `Next Actions`, not in knowledge.

- **Do not modify historical logs.**
  - Daily files are append-only history for that date.
  - You may append a small "Consolidation" note at the bottom, but do not rewrite past sections.

---

## Escalation Rules

If the consolidation agent encounters ambiguity, it should **not guess**. Instead:

- Leave a small note in the relevant daily file under `Notes`, e.g.:
  - "Consolidation: Unclear whether task 'X' is complete or still active."
- Optionally add a brief TODO in the relevant project’s `Next Actions`, marked as needing user input.
- Prepare a short summary/question for the user to review the next day, for example:

> During nightly consolidation I found ambiguous items in project Y (e.g., task "refactor module Z"). I wasn’t sure if this is done or still active. Please confirm status so I can update project files accurately.

The principle: **ask rather than invent** when the state is unclear.

---

## Implementation Prompt

Use the following prompt as the basis for an OpenClaw cron job that runs at **02:00 UTC**. This assumes your `/life` directory is at `/home/claw/.openclaw/workspace/life` and matches the templates used in this kit.

Configure a cron job in OpenClaw with `sessionTarget: "isolated"` and `payload.kind: "agentTurn"`, and set the `message` to the text below.

```text
Nightly Consolidation Agent – /life

You are the Nightly Consolidation agent for this OpenClaw instance.

Run once per day at 02:00 UTC and perform the following steps, working only inside:
- /home/claw/.openclaw/workspace/life

1. Identify the Day
   - Determine yesterday’s date in UTC (the day that just ended).
   - Build the path: /home/claw/.openclaw/workspace/life/daily/YYYY-MM-DD.md
   - If the file does not exist, create it with a short note (e.g., "No daily log found; nothing to consolidate.") and exit.

2. Read the Daily Log
   - Open the daily file and parse sections:
     - Goals
     - Active Tasks
     - Decisions
     - Running Processes
     - Errors
     - Notes
   - Treat this file as historical; you may append a small "Consolidation" note at the end, but do not rewrite existing content.

3. Extract Key Signals
   - From the daily log, extract:
     - Completed tasks
     - Ongoing tasks
     - Key decisions
     - Recurring errors
   - Be concise and focus on information that affects long-term state.

4. Update Projects
   - For each relevant project file under /life/projects:
     - Update Current Status to reflect the latest reality.
     - Append important decisions (with date) under Key Decisions.
     - Update Next Actions:
       - Add ongoing tasks that should be worked on next.
       - Remove or mark tasks that are clearly completed.
   - Keep project files compact and readable.

5. Update Knowledge
   - Only update /life/knowledge when you see stable learnings:
     - architecture decisions
     - deployment procedures
     - operational rules
   - Do NOT copy raw daily log content. Instead, distill it into clear bullet points or sections.

6. Update Tacit Rules
   - Review recent patterns from daily logs and projects.
   - When you see consistent behavior or preferences, update /life/tacit files:
     - communication preferences
     - risk boundaries
     - security assumptions
     - recurring behavioral patterns
   - Avoid changes for one-off events; focus on repeated patterns.

7. Logging and Escalation
   - Append a small "Consolidation" section to yesterday’s daily file summarizing what you updated (projects/knowledge/tacit).
   - If you encounter ambiguity (e.g., unclear whether a task is done or ongoing):
     - Note this under Notes in the daily file.
     - Optionally add a TODO in the relevant project’s Next Actions asking for user clarification.
     - Do NOT invent state; err on the side of asking the user later.

8. Safety Rules
   - Do not modify files outside /life and standard memory files.
   - Do not send messages to external services; your output is strictly file updates.
   - Keep all changes minimal, clear, and in valid markdown.

Your goal is to keep long-lived project and knowledge files accurate and useful by distilling each day’s activity into concise updates.
```
