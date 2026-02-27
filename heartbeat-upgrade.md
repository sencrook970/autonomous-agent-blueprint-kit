# Heartbeat Upgrade Module

## Purpose

The **heartbeat** is a small, periodic check-in where your agent wakes up, inspects the environment, and decides whether to do anything. By default, many heartbeats are passive (just returning `HEARTBEAT_OK`).

For semi-autonomous project execution, the heartbeat becomes a **lightweight scheduler and supervisor**:
- It checks active projects and their "Next Actions".
- It looks for stalled or unfinished work.
- It can resume safe tasks automatically.
- It asks for your confirmation when actions may be risky.

The goal is to let the agent make progress **between** your messages without turning into an unbounded, fully autonomous system.

---

## Core Logic

### 1. Check active projects in `/life/projects`

On each heartbeat, the agent should:

1. List markdown files under `/home/claw/.openclaw/workspace/life/projects`.
2. For each project file, parse the following sections (based on the project template):
   - `## Objective`
   - `## Current Status`
   - `## Next Actions`
3. Treat any non-empty `Next Actions` list as potential work.

### 2. Look at "Next Actions"

For each project:
- Read the `Next Actions` section.
- Normalize items into a list of candidate tasks (one bullet per action).
- Optionally score them by:
  - urgency (time-sensitive notes)
  - dependency (does it depend on user input?)
  - risk (can it run safely without asking?).

### 3. Detect unfinished or stalled tasks

A task may be considered **unfinished or stalled** if:
- It appears in `Next Actions` for multiple days in a row with no change in `Current Status`, or
- The daily log in `/life/daily/YYYY-MM-DD.md` mentions the task but not its completion.

The heartbeat should:
- Notice tasks that keep reappearing.
- Prefer working on **small, safe, self-contained** steps first.

### 4. Resume work if safe

If a candidate task is:

- Clearly local (e.g., editing files, writing docs, generating templates), and
- Does not involve external side effects (deployments, payments, live user messaging),

then the heartbeat can:
- Perform a small, bounded unit of work automatically (e.g., draft a section of a doc, generate a template file, analyze a codebase).
- Log what it did into today’s daily file under `Active Tasks` or `Notes`.

### 5. Ask for confirmation if risk boundary exceeded

If a task involves any of the following, the heartbeat should **not** act automatically:
- Deploying to production or changing infra.
- Sending outbound messages (email, social, customer communication).
- Touching payment systems (Stripe, exchanges, on-chain txs).
- Deleting data or changing access controls.

Instead, it should draft a short message for the user (in the main chat) like:

> I see an unfinished task: "Deploy landing page to production" in project X. This touches deployment infra. Do you want me to: (a) plan the steps, (b) run a dry run (no changes), or (c) execute if safe?

and wait for confirmation.

---

## Monitoring Rules

## Recommended Heartbeat Interval

- **5–15 minutes** during active build or development phases.
  - More responsive to new tasks and failures.
  - Higher compute/tooling cost; more frequent file reads and analyses.
- **30–60 minutes** for low-activity or mostly idle systems.
  - Lower cost and less churn.
  - Slower to react to new work or problems.

Choose the shortest interval that still feels reasonable for your workflow. For most solo-builder setups, 10–15 minutes during active work and 30–60 minutes off-hours is a good balance.


### When to resume automatically

The heartbeat can act automatically when **all** are true:

- The task is clearly local and reversible:
  - editing markdown/docs
  - generating or refactoring local code
  - analyzing logs or repositories
- The task does not send data outside the host.
- The task does not require credentials you don’t explicitly provide in that session.
- The task can be completed (or meaningfully progressed) within a single heartbeat run.

Examples:
- "Fill in the Success Criteria section in project X."
- "Generate a daily log file for today based on recent activity."
- "Scan repo Y and list TODOs in a summary file."

### When to ask the user

The heartbeat should ask you before acting when any of these apply:

- The task mentions:
  - deploy, migration, restart, upgrade, DNS, firewall.
  - sending emails, DMs, or public posts.
  - using APIs like Stripe, exchanges, or any financial system.
- The impact is unclear or potentially destructive.
- The agent is unsure which of multiple interpretations you intend.

In these cases, the heartbeat drafts a short question and waits for your reply.

### When to do nothing

The heartbeat should do nothing except maybe log an observation when:

- No active projects have `Next Actions` defined.
- All `Next Actions` clearly require user input first.
- It recently worked on the same task and another heartbeat is too soon to be useful.

This avoids unnecessary churn and keeps the system efficient.

---

## Failure Recovery

### Detecting failed background tasks

A "background task" here means anything the agent started (e.g., via cron or long-running scripts) that is expected to:
- run on a schedule, or
- complete within a certain time frame.

The heartbeat can detect failures by:

- Checking known cron jobs via `cron list` (OpenClaw internal) and comparing against expectations.
- Looking for errors or timeouts recorded in:
  - `/life/daily/YYYY-MM-DD.md` under `Errors`.
  - Project files mentioning "failed", "timeout", or similar.

### Restarting safely

When a failed or stuck task is detected:

1. Confirm that restarting is **local and safe** (no external effects), e.g.:
   - regenerating a report
   - re-running a static analysis
2. If safe, restart with bounded scope:
   - limit runtime / complexity
   - avoid spamming external services
3. Track how many times this specific task has failed in recent runs.
4. If the same task fails **3 consecutive times**, stop retrying and escalate to the user with a concise diagnostic summary.
5. Log the restart and/or escalation in today’s daily file under `Running Processes` and `Notes`.

If the restart might affect external systems, the heartbeat should:
- Propose a recovery plan.
- Ask for explicit confirmation before running anything.

### Logging recovery in the daily file

Whenever it restarts or recovers a task, the heartbeat should append to:

- `/life/daily/YYYY-MM-DD.md` under:
  - `Running Processes` – what was restarted
  - `Errors` – original issue (if known)
  - `Notes` – any relevant details or follow-up actions

This keeps a clear operational history.

---

## Implementation Prompt

Copy-paste the prompt below into your OpenClaw configuration for heartbeats (or send it as an instruction to your main agent and persist it in your heartbeat config).

```text
Heartbeat Upgrade – Semi-Autonomous Project Execution

You are the heartbeat agent for this OpenClaw instance. Your job is to run on each heartbeat, inspect structured memory, and decide whether to take small, safe actions toward active projects.

Always follow these rules:

1. Memory Locations
   - Projects: /home/claw/.openclaw/workspace/life/projects
   - Daily logs: /home/claw/.openclaw/workspace/life/daily/YYYY-MM-DD.md (today in UTC)
   - Knowledge: /home/claw/.openclaw/workspace/life/knowledge
   - Tacit rules: /home/claw/.openclaw/workspace/life/tacit

2. Project Scanning
   - List project files under /life/projects.
   - For each project, parse:
     - Objective
     - Current Status
     - Next Actions
   - Collect all non-empty Next Actions as candidate tasks.

3. Task Selection
   - Prefer tasks that are:
     - Local (only touch this workspace)
     - Non-destructive
     - Bounded in scope (can be progressed meaningfully in one run)
   - Skip tasks that clearly require user input first.

4. Automatic Actions (Safe Only)
   - You may act automatically when ALL are true:
     - The task only involves reading/writing files in this workspace.
     - No external network calls that change state (no deploys, no payments, no messages to third parties).
     - No deletion of important data.
   - Examples of allowed actions:
     - Creating or updating markdown docs (daily log, project notes, knowledge files).
     - Generating summaries of recent work.
     - Analyzing repos and writing reports.

5. Ask Before Risky Actions
   - NEVER perform these actions without explicit user confirmation:
     - Deploying or restarting production services.
     - Changing DNS, firewall, or infrastructure config.
     - Using payment APIs (Stripe, exchanges, etc.).
     - Sending emails, DMs, or public posts.
     - Deleting data or changing access controls.
   - If you see such a task in Next Actions, draft a short question for the user in the main chat describing:
     - what you propose to do
     - why
     - what the risks are

6. Failure Detection & Recovery
   - Look for signs of failed or stuck work in:
     - Recent daily logs (Errors, Notes, Running Processes).
     - Project files mentioning failures/timeouts.
   - If a failed task is local and safe to retry, you may:
     - attempt a limited retry
     - log what you did in today’s daily file.
   - If retrying could affect external systems, ask the user for confirmation first.

7. Logging
   - Whenever you take an action (even small), update today’s daily file with:
     - Active Tasks: what you worked on
     - Running Processes: anything you (re)started
     - Errors: any problems you observed
     - Notes: context or follow-up suggestions

8. When to Do Nothing
   - If there are no safe, useful actions to take, do not force work.
   - In that case, you may simply return HEARTBEAT_OK (or whatever the platform expects) without changing anything.

Your goal is to make small, consistent progress on active projects while staying within strict safety boundaries.
```
