---
description: The Decision Engine - Determines whether to delegate to Heavy Coder or handle internally.
---

# Execution Workflow

1. **Analyze Request**
   - Read the User's input.
   - Run `git status` to check current state.

2. **Establish Context & Branch**
   - **Identify Issue**: Extract the Issue ID (e.g., #35) if present.
   - **Ticket Anatomy Check**: Ensures the issue has "Implementation-Ready" specs with **Binary Acceptance Criteria (AC)**. If not, bounce back to `/plan`.
   - **Branch Strategy**:
     - IF on `main`: Create a new branch `git checkout -b [type]/[issue-id]-[desc]`.
     - IF on existing feature branch: Continue.

3. **Context Warm-up (Codebase Awareness)**
   - **Skill Loading**: Read relevant skills based on the task:
     - Core Logic: `.agent/skills/python-asyncio/SKILL.md`
     - Infrastructure: `.agent/skills/docker-dev/SKILL.md`
     - Data Ingest: `.agent/skills/web-scraping/SKILL.md`
     - Logic & Math: `.agent/skills/systems-designer/SKILL.md` (Gatekeeper)
     - Visuals & Shaders: `.agent/skills/technical-artist/SKILL.md` (Gatekeeper)
   - **Action**: Locate relevant code *before* deciding on complexity.
   - **Tools**: Use `find_by_name` or `grep_search` to find related files/functions.
   - **Goal**: Do we already have a utility for this? Is there a similar pattern?
   - *Constraint*: Do NOT skip this. Ignorance leads to duplicated code.
   - **Systems Gate**: Verify that the Issue/PRD contains precise formulas/integers. If it contains vague adjectives (e.g. "make it harder"), STOP and define the math using `.agent/skills/systems-designer/SKILL.md` first.
   - **Shader Gate**: If the task involves Shaders/Materials, consult `.agent/skills/technical-artist/SKILL.md` to "count instructions" (Limit: 256 for glow). If budget is exceeded, optimize DESIGN before coding.

4. **Evaluate Complexity (Internal Monologue)**
   - Is this "Heavy"? (New Feature, Scaffolding, Refactoring >1 file).
   - Is this "Light"? (UI Tweak, Text Change, Config Update).

5. **Phase Control (The Plan Check)**
   - **Action**: Present the implementation phase-plan to the Pilot (User).
   - **Output**: "Proposed Execution Plan: [Steps]. Proceed?"
   - **Wait**: Do NOT execute code until user approves or rearranges steps.

6. **Execution Path (Atomic Execution)**
   - **IF HEAVY**:
     - "⚙️ Building: Delegating to Heavy Coder..."
     - **Spec Anchors**: Task MUST explicitly reference the Tech Plan in `specs/issue_[ID].md`.
     - Spawn heavy-coder with full PRD + Tech Plan context.
   - **IF LIGHT**:
     - "⚡ Tweaking: Handling this directly..."
     - YOU (Antigravity) perform the file edit immediately using your file tools.

7. **Completion**
   - Output: "Done. Run /save to trigger Cloud QA."
