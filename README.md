# Course Context Agent (`AGENTS.md` Template)

A lightweight, token-efficient AI study and project assistant template for any college course, created by Matthew Carlson

Instead of feeding an AI agent dozens of slides and PDFs on every prompt, this setup uses a **tiered context architecture** defined in `AGENTS.md` so your agent stays grounded in your actual course materials, avoids hallucinations, and keeps token usage low.

All personal details (school, course, and optional Canvas API token) live in a single gitignored file (`course_config.txt`), so you never have to edit `AGENTS.md`.

---

## How It Works

When you ask a question or work on an assignment, the agent follows a strict lookup order:

1. **`course_config.txt`** — Reads your course name, school, and optional Canvas credentials.
2. **`Master_Context.md` (Index)** — Checked first to find which summary file contains the answer.
3. **`Context Files/` (Executive Summaries)** — Concise unit summaries (`UnitX_Context.md`) and course-wide docs (`Syllabus_Context.md`, `Project_Context.md`).
4. **`Class Content/` (Raw Source Files)** — Read only when a context file doesn't exist yet or lacks detail; the agent then creates/updates the summary and `Master_Context.md`.
5. **Canvas API / General Knowledge (Fallback)** — If info isn't in your local files, the agent tells you what's missing and asks whether to pull updates from Canvas or supplement with clearly labeled `[General Knowledge]`.

---

## Repository Structure

```text
├── AGENTS.md                   # Generic agent rules, workflow, and templates
├── course_config.example.txt   # Template config (copy to course_config.txt)
├── course_config.txt           # Your personal course & Canvas config (gitignored)
├── Master_Context.md           # Auto-maintained index of all context files
├── Context Files/
│   ├── assets/                 # Extracted diagrams/graphs linked in summaries
│   └── Unit1_Context.md        # Concise per-unit summaries
└── Class Content/              # Your raw slides, PDFs, and Canvas downloads (gitignored)
```

---

## Quick Start

1. **Clone or download this repository** and open it in any AI coding assistant or IDE that supports `AGENTS.md` (e.g., Antigravity, Cursor, Codex, etc.).
2. **Create your config file**:
   - Copy `course_config.example.txt` to `course_config.txt`.
   - Fill in `SCHOOL_NAME`, `COURSE_NAME`, and `COURSE_CODE`.
   - *(Optional)* Add `CANVAS_BASE_URL` and `CANVAS_ACCESS_TOKEN` if you want the agent to pull course materials from Canvas.
3. **Add your course files** into `Class Content/`.
4. **Keep secrets and copyrighted files out of Git** by adding this to `.gitignore`:
   ```gitignore
   course_config.txt
   Class Content/
   ```

---

## Example Prompts

- **Build your first summary:**
  > *"I added the syllabus and Unit 1 slides to `Class Content/`. Create `Syllabus_Context.md`, `Unit1_Context.md`, and initialize `Master_Context.md`."*
- **Study for an exam:**
  > *"Quiz me on the key terms and instructor emphasis points from Unit 2."*
- **Work on an assignment:**
  > *"Outline my final project based on the rubric in `Class Content/`."*
- **Sync new material from Canvas:**
  > *"We covered a new module today—check Canvas for new files and update our context."*
