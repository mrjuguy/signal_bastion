---
description: Installs the base framework after the tech stack is chosen.
---

# Bootstrap Workflow

1. **Check Prerequisites**
   - Read `specs/tech-stack.md`.
   - **Skill Check**: Read `view_file .agent/skills/tech-advisor/SKILL.md` to verify stack choices if not fully defined.
   - Ensure the required runtime (Node, Python, Go, etc.) and tools (GitHub CLI) are installed.

2. **Scaffold**
   - Run the standard initialization command for the chosen stack (e.g., `npm create`, `pip install`, `cargo new`).
   - **Crucial**: Install the testing framework defined in `specs/tech-stack.md`.
   - **Skill Check**: Read `view_file .agent/skills/repository-management/SKILL.md` to ensure correct gitignore and folder structure standards.
   - Ask the user to confirm the folder structure.

3. **Skill Audit & Generation (The Alignment)**
   - **Context**: Run `ls -R .agent/skills` to see what is currently available.
   - **Analysis**: Compare the existing skills against `specs/tech-stack.md`.
   - **Gap Check**:
     - *Missing*: Are we using a framework (e.g., FastAPI, Next.js) that has no corresponding `SKILL.md`? -> **Create it.**
     - *Mismatch*: Do we have a skill that conflicts with the platform (e.g., `expo` skill in a Web project)? -> **Delete or Archive it.**
     - *Retuning*: Does a generic skill (e.g., `react-components`) need specific rules for this project (e.g., "Use `div` NOT `View`")? -> **Update it.**
   - **Validation**: Ensure `project-vision.md` or `specs/tech-stack.md` are referenced in the new skills to ground them in reality.

4. **Workflow Tuning (The Wiring)**
   - **Goal**: Ensure the operating system (Workflow files) references the new hardware (Skills).
   - **Target Files**:
     - `.agent/workflows/plan.md` -> Update "State Analysis" step.
     - `.agent/workflows/execute.md` -> Update "Context Warm-up" step.
     - `.agent/workflows/review.md` -> Update "The Reviewer" step.
   - **Action**: Use `replace_file_content` to inject the paths of the *new* skills (e.g., `.agent/skills/nextjs/SKILL.md`) into these workflows.
   - *Constraint*: Do NOT leave references to irrelevant skills (e.g., remove `expo` if it's a web project).
