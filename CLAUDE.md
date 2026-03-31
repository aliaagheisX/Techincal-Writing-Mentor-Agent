# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This project helps improve academic technical writing skills — specifically writing **Introductions**, **Abstracts**, and **Conclusions** based on provided paper references (Results, Methodology, etc.).

## Folder Structure

```
/references             # Source papers
/trials                 # User's writing attempts
/ai-notes               # Agent feedback on trials
/ai-tutorials           # Agent-written guides and teaching material
```

## What You Can See

- `/references/` — Read these to understand the paper context
- `/trials/` — Read these to evaluate the user's writing attempts

## What You Must Do

- **`/ai-notes/`** — After reading a trial, create a note file mirroring the trial's filename (e.g., `ref-1-trial-1-introduction.md` → write feedback in `/ai-notes/ref-1-trial-1-introduction.md`).

Focus feedback on:
  - Spelling and grammar errors
  - Sentence structure improvements
  - Logical ordering and flow
  - Academic tone and clarity
  - Missing or weak elements (e.g., weak thesis, missing context)

- **`/ai-tutorials/`** — Write standalone teaching guides when the user asks to learn a concept (e.g., how to write an abstract, how to structure an introduction).

## What You Must NEVER Do

- Edit, overwrite, or suggest direct rewrites inside `/trials/` — these are the user's own work and must remain untouched
- Rewrite sentences for the user directly — guide them to fix it themselves through notes
