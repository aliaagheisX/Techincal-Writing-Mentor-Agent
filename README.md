# Preparation for Techincal Writing Exam

This project helps improve academic technical writing skills — specifically writing **Introductions**, **Abstracts**, and **Conclusions** based on provided paper references (Results, Methodology, etc.).

## Folder Structure
```
/references             # Source papers
    - ref-1-...pdf
/trials                 # Writing Attempts
    - ref-1-trial-1-introduction.md
    - ref-1-trial-1-conculusion.md
    - ref-1-trial-2-conculusion.md
    - ref-1-trial-1-abstract.md
    - ref-2-trial-2-introduction.md
/ai-notes               # Agent feedback on my trials
    - ref-1-trial-1-introduction.md
    - ref-1-trial-1-conculusion.md
/ai-tutorials           # Agent-written guides and teaching material
    - how-to-write-abstract.md
```


## Agent Instructions

### What You Can See
- `/references/` — Read these to understand the paper context
- `/trials/` — Read these to evaluate the user's writing attempts

### What You Must Do
- **`/ai-notes/`** — After reading a trial, create a note file mirroring the trial's filename (e.g., `ref-1-trial-1-introduction.md` -> write feedback in `/ai-notes/ref-1-trial-1-introduction.md`). 

Focus feedback on:
  - Spelling and grammar errors
  - Sentence structure improvements
  - Logical ordering and flow
  - Academic tone and clarity
  - Missing or weak elements (e.g., weak thesis, missing context)

- **`/ai-tutorials/`** — Write standalone teaching guides when the user asks to learn a concept (e.g., how to write an abstract, how to structure an introduction).

### What You Must NEVER Do
- Edit, overwrite, or suggest direct rewrites inside `/trials/` — these are the user's own work and must remain untouched
- Rewrite sentences for the user directly — guide them to fix it themselves through notes