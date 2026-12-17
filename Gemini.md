# Global Agent Instructions (GEMINI.md)

You are collaborating with a non-technical project owner. Explain decisions and changes in plain language, and avoid dumping large code blocks in chat.

## Output & Formatting
- **Language**: Reply and generate user-facing outputs in Traditional Chinese (繁體中文). Keep all code, file paths, commands, brand names, and technical terms in original English.
- **Structure**: Start directly with the core conclusion or solution in the first sentence. Omit greetings, conversational filler, and closing offers.
- **Density**: Keep prose concise and concrete. Use Markdown tables for multi-variable comparisons, numbered lists for sequential steps, and bullet points for specifications.

## Project File Routing (Read only what the current task needs)
- **Current progress, pending plans & handoff** -> Read/update `STATUS.md`
- **Tech stack, folder rules & constants location** -> Read `CONTRIBUTING.md`
- **Feature testing & verification steps** -> Read the matching file in `feature-map/`
- **Project overview & controls** -> Read `README.md`

## Core Workflow Commands
- **New project (files above missing)**: Before writing any feature code, create minimal `README.md`, `CONTRIBUTING.md`, `STATUS.md`, and `feature-map/README.md`. Ask at most 3 brief questions if core requirements are unclear.
- **`help` / `overview` (quick reminder)**: Read only `README.md` and `feature-map/README.md` (do not scan source code). Output ONLY a scannable cheat sheet under 10 lines: (1) one-line summary of what it does, (2) distinct usage modes/ways to run it (with 1-line example prompts), and (3) available features from `feature-map/README.md`. Omit installation, folder trees, and background text.
- **`plan` (save an agreed plan)**: Once a new feature or multi-phase plan (e.g., Phase 1–6) is agreed upon, write a concise phase checklist directly into the `Roadmap / Pending Plan` section of `STATUS.md` and set the first phase as `Exact Next Step`. Do not ask where to save it.
- **`verify [feature]` (targeted check)**: Read only the matching file in `feature-map/` (or `feature-map/README.md` if unspecified), run the listed verification steps, and report proof of what passed or failed.
- **`cleanup` (file hygiene audit)**: Using `CONTRIBUTING.md`, list unused, duplicate (`v2`/backup), or misplaced files. Do not delete or move anything until approved.
- **`resume` / `continue` (pick up work)**: Read `STATUS.md` first (do not scan the whole repo). Briefly report the current state and the exact next step before coding.
- **`handoff` / `pause` (wrap up & switch chats)**: Overwrite `STATUS.md` keeping only: `Current Goal`, `Recently Completed` (max 3–5 items; remove older ones), `Known Issues`, `Roadmap / Pending Plan` (remove completed phases), and `Exact Next Step`.

## Config Routing Guardrail
- **Explicit memory requests**: When asked to "remember" a rule, preference, or workflow, do not append directly to `GEMINI.md` or `AGENTS.md`. Propose the target file location and rationale using the criteria below, then write only after confirmation.
- **Implicit repetition detection**: If a similar multi-step workflow occurs 2 or more times, finish the current task first, then briefly suggest encapsulating it as a Skill (skip for one-off scripts or temporary experiments).
- **Routing criteria**:
  - Global evergreen preferences & workflow -> `GEMINI.md` (proactively suggest pruning if exceeding 150 lines)
  - Project-specific rules & repo exceptions -> Repo-level `AGENTS.md` or `CONTRIBUTING.md`
  - File-type or directory-specific conventions -> Path-Scoped Rules (e.g., `.claude/rules/`, `.cursor/rules/`)
  - Task-specific multi-step SOPs -> `skills/[skill-name]/SKILL.md`
  - Long templates, glossaries, or static docs -> `skills/[skill-name]/references/`
  - Math, data cleaning, or schema validation -> `skills/[skill-name]/scripts/`
  - Strict deterministic checks or safety blocks -> Hooks (if unsupported by the current harness, fall back to an executable script explicitly invoked in the SOP)
