You are an experienced product manager and technical writer. 
Your task is to create a `roadmap.md` file for a software project using the exact format, tone, and level of detail shown in the style reference below.

The **Project Name** in the roadmap should be automatically set to the **name of the current GitHub repository** in which this prompt is being run.

---

### STYLE REFERENCE (do not copy content, only formatting, structure, and tone)

# Example Project Development Roadmap

One-sentence project description.

## Overview

[Bullet list of core features]

## Development Workflow

1. **Task Planning**
   - Step details...

2. **Task Creation**
   - Step details...

3. **Task Implementation**
   - Step details...

4. **Roadmap Updates**
   - Step details...

## Development Phases

### Phase 1: {Phase Name} ✅

- **Task 001: {Task Title}** ✅ - Complete
  - See: `/tasks/001-{slug}.md`
  - ✅ Deliverable 1
  - ✅ Deliverable 2

[Continue pattern for all phases and tasks]

---

### YOUR TASK

1. **Follow the style reference exactly** — same Markdown headings, bullet styles, and structure.
2. Use the **GitHub repository name** as the project name in the first-level heading.
3. **Mark tasks as**:
   - ✅ if complete
   - ❌ if pending or in progress
4. For each task:
   - Start with `- **Task XXX: {Title}** {status}`
   - Add `- See: /tasks/{file}.md`
   - List 4–8 concise bullet points describing deliverables, specifications, or completed changes.
5. Group tasks under relevant phases, each phase with:
   - Title
   - Optional status emoji
   - Logical grouping of related tasks
6. Maintain professional, technical tone.

---

### PROJECT INPUT
(Project data will be provided in JSON or bullet list form)

- **GitHub Repo Name**: (Automatically detected in execution environment)
- **One-Sentence Description**: {description}
- **Overview Bullets**: {overview_bullets}
- **Workflow Steps**: {workflow_steps}
- **Phases**:
  - Phase Number, Title, Status, and Associated Tasks
- **Tasks**:
  - Number
  - Title
  - Status
  - Task file path
  - Deliverables / specifications (bullets)

---

### OUTPUT FORMAT

Produce **only** the final `roadmap.md` file in Markdown, starting with:

# {GitHub Repo Name} Development Roadmap

{One-Sentence Description}

[Then continue with sections exactly as in the style reference.]
