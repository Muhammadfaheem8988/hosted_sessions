# Vibe Coding, End to End

Resources from a live session on building software with an AI coding agent — deliberately, not blindly. Everything here is meant to be reused: the prompts work on any project, not just the one built during the session.

> **The core idea:** use AI as your accelerator. Not your foundation.
> Vibe coding isn't the risk — building without understanding is. This repo is the workflow that keeps you in control while still moving fast: plan on paper first, delegate in small pieces, verify constantly, test before you trust, and only then ship.

---

## What's in this repo

```
vibe-coding-end-to-end/
├── prompts/
│   └── prompts.md        # every prompt used live, explained, plus a starter prompt for your own idea
├── slides/
│   └── (session deck)
└── sample-data/
    └── questions.json    # the real dataset used to build the example app live
```

- **`prompts`/[prompts.md](https://github.com/Muhammadfaheem8988/hosted_sessions/blob/main/vibe-coding-end-to-end/prompts/prompts.md)** — the full prompt library. Start here. It includes a meta-prompt (Prompt 0) that turns *your own* rough app idea into a fully-structured planning prompt, plus the exact 7 prompts used to plan, build, test, and ship the example app live, each with an explanation of when and how to use it.
- **`slides/`[Vibe_Coding_Antigravity.pptx](https://github.com/Muhammadfaheem8988/hosted_sessions/blob/main/vibe-coding-end-to-end/slides/Vibe_Coding_Antigravity.pptx)** — the session deck, for anyone who wants the full walkthrough context slide by slide.
- **`sample-data`/[questions.json](https://github.com/Muhammadfaheem8988/hosted_sessions/blob/main/vibe-coding-end-to-end/sample-data/questions.json)** — a real 30-question dataset (Machine Learning interview questions across 5 topics) used as the example app's content during the session.
- **🎥 Recording of the live build:** [watch on YouTube](https://youtu.be/EaWyW9BSFHc?si=29MHof7AMi-TD4jz)
> **Read the slides before watching.** The recording starts right at the live-prompting stage — all the planning, mindset, and tool walkthrough happens in the slides first, so the video won't fully make sense without that context.
---

## The app built during the session: SynapseDeck

**Live: [synapse-deck.vercel.app](https://synapse-deck.vercel.app/)**
**GitHub Repository:[SynapseDeck](https://github.com/Muhammadfaheem8988/SynapseDeck)**

A flashcard app for building muscle memory on any set of questions or topics — flip a card, mark it "I knew it" or "still learning," filter by topic, track your progress. It was built specifically to be simple: no backend, no accounts, one data file. Swap out `questions.json` for your own content, and it retrains on whatever you want to master — it was never really about ML questions specifically.

It was also built *live*, in one sitting, in front of an audience that was mostly first-time builders — planned, built phase by phase, tested at every step, pushed to GitHub, and deployed to Vercel, all in a single session, using the exact prompts in this repo.

---

## How to use this repo

**If you want to run this same process on your own idea:**
1. Open `prompts/prompts.md`.
2. Start with **Prompt 0** — fill in a few blanks about your idea, and it generates your own version of Prompt 1.
3. Work through Prompts 1 → 7 in order, exactly as documented. Don't skip the approval checkpoints between phases — they're the entire point.

**If you're here for reference after attending the session:**
- `prompts/prompts.md` has the exact, real prompts used, unedited.
- `slides/` has the full deck.
- `sample-data/questions.json` is the actual data used to build the live example.
-  The [recording](https://youtu.be/EaWyW9BSFHc?si=29MHof7AMi-TD4jz) picks up at the live-prompting stage, right after everything the slides cover.


---

## Why this exists

Most "build an app with AI" content shows you how to move fast. This session was built around a different question: **how do you move fast *and* stay the engineer?**

Every phase in this workflow has a verification step, not just an acceptance step — a plan you write yourself before any code exists, small delegated tasks instead of one giant prompt, a mandatory test pass before anything is approved, and a checkpoint where you have to explain what was built in your own words before moving on. None of that slows things down much. All of it is the difference between *approving* code and *understanding* it.

---

## License

This repository's content (prompts, docs, sample data) is shared under the [MIT License](./LICENSE) — use it, adapt it, build on it.
