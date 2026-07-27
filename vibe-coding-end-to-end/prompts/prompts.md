# Vibe Coding Prompt Library
### Every prompt used in the "Vibe Coding, End to End" session — plus a starter prompt so you can run this process on your own idea.

There are two ways to use this file:

- **You have your own app idea** → start with **Prompt 0**. It turns a rough idea into your own version of Prompt 1, then you continue with Prompts 2–7 exactly as written — they're already generic.
- **You just want to see exactly what was used live** → Prompt 1 below is the real, unedited prompt used to build **SynapseDeck**, the app built during the session. Keep it as a worked example.

Every prompt is written to be pasted **as-is**. Where you see `[ ]`, that's something to fill in or swap — everything else is intentionally locked in so you're not improvising prompt wording live.

---

## PROMPT 0 — Turn your idea into your own Prompt 1
**When to use:** Before anything else, if you're doing this with your own app idea instead of SynapseDeck.
**What it does:** You give it a rough, unpolished idea. It hands back a fully-structured prompt — written the same way as Prompt 1 below — that you can paste straight into your coding agent to generate all six planning files for *your* project.
**How to use it:** Fill in the seven blanks below (short answers are fine, you don't need to overthink it), paste the whole thing into any capable AI model (Claude, Gemini, ChatGPT, or directly into your agent's chat), and copy back whatever prompt it gives you. That becomes your Prompt 1.

```
You are an expert prompt engineer who specializes in writing detailed, 
unambiguous prompts for AI coding agents (like Antigravity, Cursor, or 
similar agent-first tools).

I want you to write me ONE complete, ready-to-paste prompt that I will 
give to my coding agent to generate six planning documents for a new 
project: a PRD, an architecture doc, a rules file (AGENTS.md), a phase 
breakdown, a design doc, and a memory log stub.

Here is my raw idea. If I've left something vague, fill the gap with a 
sensible assumption rather than leaving it blank — but list every 
assumption you made at the end, outside the prompt itself.

- App name: [ ]
- One-sentence problem it solves: [ ]
- Who it's for: [ ]
- The 3–6 must-have features (a rough list is fine): [ ]
- What it should explicitly NOT do or include yet: [ ]
- Tech stack, if I already know it (leave blank and suggest one if unsure): [ ]
- Where it'll be deployed (e.g. Vercel, Netlify — leave blank if unsure): [ ]

YOUR OUTPUT
Write a single, complete prompt — not the six files themselves, the 
PROMPT that will generate them — structured exactly like this:

1. A short role/context setup for the agent.
2. A "PROJECT CONTEXT" section covering the problem, users, must-have 
   features (numbered), explicit out-of-scope items, and a fixed tech 
   stack the agent must not substitute.
3. A "YOUR TASK" section instructing the agent to create exactly six 
   files:
   - /AGENTS.md at the project root (not inside a subfolder) — a rules 
     file the agent must follow every session: the tech stack as hard 
     constraints, a list of things to never do, a rule that it must ask 
     before adding any new dependency, and a rule that it must stop and 
     wait for explicit approval before moving between phases.
   - /planning/PRD.md — Problem, Users, Must-Have Features, Constraints, 
     Out of Scope, and a Definition of Done checklist.
   - /planning/ARCHITECTURE.md — App flow, component breakdown, 
     folder/file structure, data shape, and state management approach.
   - /planning/PHASES.md — the must-have features broken into small, 
     ordered phases, each with a goal and a clear "done" definition.
   - /planning/DESIGN.md — color palette (hex codes), typography, and 
     layout notes.
   - /planning/MEMORY.md — a near-empty stub with just a "Status" 
     section and a "Log" section.
4. A "CONSTRAINTS ON THIS TASK" section: no application code yet, state 
   assumptions instead of stalling on ambiguity, and finish with a short 
   summary instead of a long explanation.
5. One explicit rule telling the agent that if any setup tool prompts 
   for a choice it can't resolve on its own (like picking a linter), it 
   should pick the most standard, widely-used option and simply note 
   that it did so — never stall waiting for an answer that won't come.

Output ONLY the finished prompt, inside a single copy-paste-ready code 
block. No preamble, no explanation before or after it.
```

---

## PROMPT 1 — Generate the six planning files (SynapseDeck, the worked example)
**When to use:** The very first thing you paste into your agent, once you're happy with your plan (or right after Prompt 0 hands you your own version of this).
**What it produces:** `AGENTS.md` at the project root, plus five files inside a `/planning` folder.
**How to use it:** Paste as-is if you're following along with SynapseDeck exactly. If you generated your own version via Prompt 0, use that instead — the structure will match.

```
You are acting as a senior product engineer setting up a brand-new project 
called SynapseDeck. Do not write or run any application code in this task — 
your only job right now is to produce planning documents.

PROJECT CONTEXT
SynapseDeck is a flashcard web app for practicing Machine Learning interview 
questions. It is a lightweight companion tool for a community initiative 
that already has a bank of ML interview questions.

Problem: students preparing for ML interviews need a fast, focused way to 
drill questions one at a time, without wading through slides or PDFs.

Users: self-learners and students preparing for ML/AI interviews, mixed 
skill level, mostly first-time users of a tool like this.

Must-have features:
1. A single flashcard view — question on the front, tap/click to flip and 
   reveal the answer on the back.
2. A "Next" button that moves to another question from the current pool, 
   without repeating a question until the pool is exhausted.
3. A topic filter dropdown with these topics: Regression, Neural Networks, 
   NLP, Feature Engineering, Model Evaluation.
4. Two buttons visible only on the answer side: "I knew it" and "Still 
   learning" — both update a per-question status stored in the browser 
   (localStorage), keyed by a stable question ID.
5. A progress indicator showing "X / Y reviewed" based on the questions 
   currently in view (respecting the active topic filter).

Explicitly out of scope for this build:
- No user accounts or login of any kind
- No syncing progress across devices or browsers
- Not the full question bank — a questions.json file with 30–50 sample 
  questions across the five topics above is enough, and it already exists 
  in the project at src/data/questions.json. Do not overwrite it.

Tech stack (fixed, do not substitute): React + Vite, Tailwind CSS, the 
existing questions.json file as the only data source, browser localStorage 
for progress — no backend, no database, no external API calls.

Target deployment: GitHub for version control, Vercel for hosting.

YOUR TASK
Create exactly six files, in these exact locations, in this exact format:

1. `/AGENTS.md` (project root — not inside /planning)
   This is a rules file your agent tooling reads automatically every 
   session. Include: the tech stack above stated as hard constraints, a 
   list of libraries/patterns to use, a list of things to never do (no 
   adding a backend, no adding auth, no new dependencies without asking 
   me first, no removing the out-of-scope items above), an explicit rule 
   that if any setup tool prompts for a choice it can't resolve itself 
   (for example, a linter picker), it should choose the most standard, 
   widely-used option and note that it did so rather than stalling, and 
   a note that the agent must stop and wait for explicit approval before 
   moving to a new phase (phases are defined in /planning/PHASES.md).

2. `/planning/PRD.md` — Sections: Problem, Users, Must-Have Features 
   (numbered, matching the list above), Constraints, Out of Scope, and a 
   short "Definition of Done" checklist for the whole app.

3. `/planning/ARCHITECTURE.md` — Sections: App flow (a short numbered 
   walk-through of what a user does, start to finish), Component 
   breakdown (list the React components you plan to create and what each 
   owns), Folder/file structure (as a tree), Data shape (the exact JSON 
   shape of one entry in questions.json), and State management approach 
   (plain useState/useEffect only — no external state libraries).

4. `/planning/PHASES.md` — Break the build into exactly 5 phases matching 
   these must-have features in this order: (1) project setup + load 
   questions.json, (2) flip card UI, (3) Next button + topic filter, 
   (4) the two progress buttons + localStorage, (5) the progress counter. 
   For each phase, list: goal, what "done" looks like, and which files 
   will be touched.

5. `/planning/DESIGN.md` — Sections: Color palette (pick a small palette 
   that fits a focused study tool — specify hex codes), Typography (font 
   choice, sizes for question text vs. answer text vs. UI labels), and 
   Layout notes (card should be centered, mobile-first, generous spacing).

6. `/planning/MEMORY.md` — Create this as a near-empty stub for now. 
   Include only a "Status" section that says "Project not yet started" 
   and a "Log" section with today's date and the line "Planning files 
   created." This file will be updated by you at the end of every future 
   phase — do not fill it in further right now.

CONSTRAINTS ON THIS TASK
- Do not create any component files, config files, or package.json yet — 
  planning documents only.
- If anything above is genuinely ambiguous, do not stop and ask — state 
  your assumption clearly inside the relevant file and proceed.
- When finished, give me a short summary (5 lines max) of what you 
  created and where, then stop.
```

---

## PROMPT 2 — First live prompt: make the agent prove it read everything
**When to use:** Immediately after Prompt 1 (or Prompt 0's output) finishes running.
**What it does:** Forces the agent to demonstrate understanding before writing a single line of code — this is your first real checkpoint.
**How to use it:** Paste as-is. Read its answer out loud (or to yourself) and actually check it against your own plan before replying "start Phase 1."

```
Before we write any code, read /AGENTS.md and every file inside /planning 
in full.

Then, in your own words — not a copy of the files — summarize back to me:
1. What the app actually does, in two sentences.
2. Who it's for.
3. What Phase 1 specifically involves, and what "done" looks like for it.
4. Any single rule from AGENTS.md you think is most important to not break.
5. Anything in the plan that feels ambiguous, risky, or worth double-checking 
   before we start.

Do not write or run any code in this response. Wait for me to explicitly 
say "start Phase 1" before you begin building anything.
```

**Why this matters more than it looks:** this is your on-the-spot proof that the agent actually understood the plan, not just that it had access to the files. If its summary is off, you've caught a misunderstanding before a single line of code exists.

---

## PROMPT 3 — Phase build template (reuse once per phase)
**When to use:** Once per phase, in order — don't send the next one until you've reviewed and approved the previous phase's result.
**What it does:** Delegates exactly one scoped unit of work, forces the agent to test its own output, and builds in a hard stop before it can run ahead of you.
**How to use it:** Swap the phase number each time. Never skip the approval step, even if you're in a hurry.

```
Start Phase [1] from /planning/PHASES.md — and only this phase.

Rules for this task:
- Follow AGENTS.md and DESIGN.md exactly. Do not introduce any dependency, 
  pattern, or file structure not already described in /planning.
- If this phase requires any tooling that isn't installed yet, install 
  only what's needed for this phase — nothing extra "while you're at it."
- When the code is written, use the integrated browser to actually test 
  the feature yourself before reporting back — click it, don't just read 
  it.
- Give me a short walkthrough (screenshots or a description of what you 
  clicked and saw) proving the phase's "done" criteria are met.
- Update /planning/MEMORY.md: mark this phase as complete, note which 
  files were created or changed, and note what the next phase will need 
  to touch.
- Then STOP. Do not start the next phase, even if it seems obvious what 
  comes next. Wait for my explicit approval.
```

*Swap `[1]` for `2`, `3`, `4`, `5` as you move through the build.*

---

## PROMPT 4 — Testing prompt
**When to use:** After each phase reports back as "done," before you approve it and move on — repeat this every phase, not just once at the end.
**What it does:** Separates "looks done" from "is actually done" — automated tests plus a manual walkthrough, cross-checked against your own plan.
**How to use it:** Paste as-is after every phase. If it comes back with any FAIL, don't approve — ask it to fix and re-run this same prompt.

```
Before I approve this phase, verify it properly:

1. If no test tooling exists in this project yet, set up a lightweight 
   option appropriate for the stack (for example, Vitest with React 
   Testing Library) as part of this step — don't skip testing just 
   because nothing's installed.
2. Write and run automated tests for what this phase added. Be specific 
   to the feature — for example, if this phase added a topic filter, 
   test that selecting a topic only shows matching questions, and that 
   switching back to "All" restores the full set.
3. Separately, do a manual click-through as if you were a real user: 
   describe each click you made and exactly what happened.
4. Cross-check the result against the relevant "Definition of Done" item 
   in PRD.md and against every rule in AGENTS.md that applies to this 
   phase.
5. Report clearly: what passed, what failed, and what you changed to fix 
   any failure. If you changed something to fix a failure, explain what 
   was wrong before you explain the fix.

Do not tell me it's done unless every check above actually passed.
```

---

## PROMPT 5 — "Explain it back to me" prompt (the engineer checkpoint)
**When to use:** Once, on whichever phase involves the most meaningful logic (not the simplest one — pick the phase you'd be most tempted to just wave through).
**What it does:** This is the live proof of "could I actually explain this to someone else" — the single habit that separates *approving* code from *understanding* it.
**How to use it:** Fill in the bracket with the specific feature, then after the agent answers, explain it back yourself, in even simpler words, out loud or on paper. The gap between its explanation and yours is the entire point.

```
Explain what the code for [the flip card logic / the progress tracking / 
name the feature] does, in plain, non-technical language, as if 
explaining it to someone who has never written code. Walk through it 
step by step: what happens when the user acts, what data changes, and 
where that data goes. Do not use jargon without immediately explaining 
it in one plain sentence.
```

---

## PROMPT 6 — Pre-deploy verification
**When to use:** Right before you deploy — your last checkpoint before anything goes live.
**What it does:** A final, non-negotiable checklist so "it works on my machine" doesn't become "it's broken in production."
**How to use it:** Paste as-is. Don't deploy until every line reports PASS.

```
We're about to deploy. Before we do, run through this checklist and 
report pass/fail on each line — don't skip any:

1. Every phase in /planning/PHASES.md is marked complete in MEMORY.md.
2. No console errors or warnings when the app runs.
3. No leftover debug console.log statements in the code.
4. No hardcoded secrets, API keys, or personal data anywhere in the code.
5. .gitignore correctly excludes node_modules and any local env files.
6. The build actually succeeds locally (run the production build command 
   and confirm it completes without errors).
7. The app is usable on a small (mobile-width) screen, not just full 
   desktop width.
8. Every must-have feature from PRD.md works when you test it one more 
   time, back to back, in a single pass.
9. A short README.md exists at the project root explaining what the app 
   is and how to run it locally.

Report each item as PASS or FAIL with a one-line reason. If anything 
fails, fix it and re-run the full checklist before telling me we're 
ready.
```

---

## PROMPT 7 — Live bug-recovery prompt
**When to use:** Only if something visibly breaks. Don't quietly fix it yourself first — use this, and actually read what comes back before touching anything.
**What it does:** Forces a diagnose-before-fix habit instead of guess-and-check, and keeps the blast radius of any fix small and visible.
**How to use it:** Describe exactly what you're seeing, as specifically as possible — vague bug reports get vague answers.

```
This isn't working as expected: [describe exactly what you're seeing — 
e.g., "clicking 'I knew it' doesn't change the progress counter"].

Before changing anything:
1. Tell me what you think is happening and why.
2. Point to the specific file and line you suspect is the cause.
3. Tell me how you'll verify that's actually the cause before fixing it.

Only after that — fix it, touching as few files as possible, and show me 
a clear before/after so I can see exactly what changed and why it now 
works. If the fix requires touching more than one file, explain why that 
was necessary.
```

---

## Quick reference

| Prompt | Use when | Purpose |
|---|---|---|
| 0 | Before anything, if using your own idea | Generate your own Prompt 1 |
| 1 | First prompt into the agent | Generate the six planning files |
| 2 | Right after Prompt 1 | Prove the agent understood the plan |
| 3 | Once per phase | Build one scoped phase at a time |
| 4 | After each Prompt 3 | Verify before approving each phase |
| 5 | Once, on a substantial phase | The "explain it back" checkpoint |
| 6 | Right before deploying | Final pre-launch checklist |
| 7 | Only if something breaks | Diagnose-first bug recovery |
