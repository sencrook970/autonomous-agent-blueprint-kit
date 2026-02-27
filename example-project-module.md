# Example Mini Autonomous Project – "Autonomous Landing Page Builder"

## Purpose

This example project shows how **memory**, **heartbeat**, and **nightly consolidation** work together in a real, low‑risk project.

You will:
- Define a project file in `/life/projects`.
- Log work daily in `/life/daily`.
- Let the heartbeat agent help with content generation and structure.
- Let nightly consolidation keep the project file accurate over time.

No payments. No user-facing messaging. The impact is limited to files in your workspace and a local/static deployment.

---

## Project Overview

**Goal:** Build and deploy a simple static landing page using OpenClaw, tracked entirely through `/life`.

- The landing page can be a single HTML file with:
  - Headline
  - Subheading
  - Feature list
  - Call-to-action button (no real backend)
- All planning, progress, and learnings are stored in:
  - `/life/projects/autonomous-landing-page.md`
  - `/life/daily/YYYY-MM-DD.md`
  - `/life/knowledge/*.md` (for reusable deployment notes)

Risk is deliberately low:
- No payments.
- No emails/DMs.
- Deployment can be to a simple static host you control (e.g., nginx, GitHub Pages, or similar).

---

## Step 1 – Create Project File

Create the file:

`/home/claw/.openclaw/workspace/life/projects/autonomous-landing-page.md`

### Sample Project File

You can use this as a starting point:

```markdown
# Autonomous Landing Page

## Objective
Build a simple static landing page that explains the Autonomous Agent Blueprint Kit and collects interest (via a non-functional CTA button or a mailto link), using only static files.

## Scope
- In scope:
  - Single-page HTML/CSS landing page.
  - Basic responsive layout (desktop + mobile friendly enough).
  - Content written and iterated with the help of the agent.
  - Local testing and simple static deployment.
- Out of scope:
  - Payments or checkout.
  - Complex backend or databases.
  - Full marketing funnel or analytics integration.

## Constraints
- Keep implementation simple (one HTML file + one CSS file).
- No production database or stateful services.
- Use only tools available on the current host (no new SaaS dependencies).
- Time-box content iterations to avoid endless tweaking.

## Success Criteria
- A deployed landing page reachable at a stable URL or local server.
- Clear, concise copy that explains:
  - What the kit is
  - Who it’s for
  - What problems it solves
- Project file and daily logs accurately reflect what was done.

## Current Status
- Project created but page not yet implemented.
- Requirements and constraints documented.

## Key Decisions
- Use a single static HTML page with separate CSS file.
- Keep deployment minimal (e.g., simple static hosting or local nginx).
- No payments or complex forms in v1.

## Next Actions
- Draft initial landing page copy (headline, subheadline, bullet list of benefits, CTA text).
- Generate base HTML structure for the landing page.
- Add simple CSS for layout and typography.
- Test locally (e.g., open in browser or serve via simple HTTP server).
- Decide on and document deployment method (e.g., nginx config, GitHub Pages, or similar).
```

You can adjust wording to match your actual product, but keep the structure the same.

---

## Step 2 – Daily Logging

Each day you work on the landing page, log activity in:

`/home/claw/.openclaw/workspace/life/daily/YYYY-MM-DD.md`

Using the daily template, you would note things like:

- **Starting build**
  - "Set up `autonomous-landing-page.md` project file."
- **Creating files**
  - "Created `landing/index.html` and `landing/styles.css` in the workspace."
  - "Agent drafted initial copy for headline and features section."
- **Testing locally**
  - "Served page with `python -m http.server` and checked layout on desktop and mobile."
- **Deployment steps**
  - "Configured nginx to serve `/var/www/landing` at `https://example.com/landing`."
  - "Uploaded static files and verified 200 OK response."
- **Errors encountered**
  - "CSS not loading due to wrong relative path; fixed `<link>` href."
  - "Nginx config syntax error; corrected and reloaded service."

The daily file is your **raw log**. Don’t worry about perfection—nightly consolidation will extract what matters for the long-term project view.

---

## Step 3 – Heartbeat Interaction

With the heartbeat upgrade in place, the agent will periodically:

1. Scan `/life/projects/autonomous-landing-page.md`.
2. Read the `Next Actions` list.
3. Select safe, local actions it can perform automatically.

### What heartbeat can do automatically

Examples of safe automatic actions for this project:

- **Draft page content**
  - Generate or refine sections of copy (headline, subheadline, features, CTA) and write them into a markdown scratch file or directly into `landing/index.html`.

- **Generate HTML structure**
  - Create or update `landing/index.html` with:
    - `<head>` metadata
    - `<header>` with headline
    - `<section>` for features
    - `<footer>` with simple text

- **Refine structure and styles**
  - Propose or apply small layout improvements in `styles.css`.
  - Keep changes localized and reversible.

- **Update daily file**
  - Append brief notes under `Active Tasks` / `Notes` describing what was generated or updated.

These actions are local to the repo, have no external side effects, and are reversible.

### What heartbeat must ask about

The heartbeat must **not** deploy or change infrastructure without your explicit confirmation. For this project, that includes:

- Creating or modifying nginx configs.
- Pushing to a remote server.
- Publishing to GitHub Pages or any external host.

Instead, the heartbeat should:

- Detect `Next Actions` like "Deploy landing page to production" or "Update nginx config".
- Draft a message asking you:
  - whether to proceed,
  - whether to only plan the steps,
  - or whether to skip for now.

Example prompt from the heartbeat:

> I see a pending task in `autonomous-landing-page.md`: "Decide on and document deployment method". I can propose deployment steps for a static nginx setup or GitHub Pages. Which do you prefer?

---

## Step 4 – Consolidation

At 02:00 UTC, the nightly consolidation job runs and:

1. Reads yesterday’s daily log.
2. Extracts:
   - completed tasks (e.g., "base HTML generated", "CSS added")
   - ongoing tasks (e.g., "refine responsive layout")
   - key decisions (e.g., "chose nginx for deployment")
   - recurring errors (e.g., repeated CSS path issues)
3. Updates the project file `autonomous-landing-page.md`:
   - **Current Status**
     - Update to reflect milestones: "HTML structure complete", "Initial content in place", etc.
   - **Key Decisions**
     - Add dated decisions like "2026-03-01 – Selected nginx for hosting the landing page."
   - **Next Actions**
     - Move completed tasks out.
     - Add new, clearer next actions based on what remains.
4. Updates knowledge if needed:
   - If you finalized a reusable nginx config or GitHub Pages setup, create or update a knowledge file like:
     - `/life/knowledge/static-landing-deployment.md`
   - Document:
     - directory structure
     - deployment commands
     - caveats and rollback steps

Nightly consolidation ensures that the project file always reflects the latest state without being clogged with raw log noise.

---

## Step 5 – What This Demonstrates

This mini project shows how the pieces of the Blueprint Kit work together:

- **Structured autonomy**
  - The agent doesn’t guess randomly; it follows `Next Actions` in the project file.

- **Safe boundaries**
  - Heartbeat only performs local, reversible tasks automatically.
  - Risky actions like deployment always require your confirmation.

- **Incremental progress**
  - Heartbeat makes small, safe contributions (copy, HTML, CSS) over time.
  - You can work manually or let it help in the background.

- **Self-documentation**
  - Daily logs capture raw activity.
  - Nightly consolidation distills that into updated project status and knowledge.
  - Tacit rules can evolve as you prefer certain patterns (e.g., tone of landing page copy, deployment preferences).

By replicating this "Autonomous Landing Page Builder" project, users see a complete, low-risk example of how to:
- define a project,
- track it in `/life`,
- let heartbeat assist safely,
- and rely on nightly consolidation to keep everything coherent over days and weeks.

## Observable Autonomy Milestones

Day 1:
- Agent reads the project file and drafts initial landing page copy automatically.

Day 2:
- Agent generates the base HTML structure from the "Next Actions" list without being prompted.

Day 3:
- Agent logs its progress in the daily file automatically after making safe changes.

Day 4:
- Agent detects a deployment-related task and pauses to ask for confirmation instead of executing it.

By Day 7:
- The project file accurately reflects current status via nightly consolidation.
- Completed tasks are removed from "Next Actions".
- The agent continues making small, safe improvements autonomously.
