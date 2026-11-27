---
name: project-based-learning
description: Design project-based learning experiences (PBL) for acquiring a specific skill or subject. Use when the user wants to learn by building, experimenting, and solving progressively challenging problems. Produces a PDF project specification with milestones and predefined validation criteria.
---

---

name: project-based-learning
description: Design project-based learning experiences for acquiring a specific skill through practical problem-solving. Use when the user wants to learn by building progressively challenging projects. Produces a structured Markdown project specification with milestones and validation criteria.

---

# Learning Project

Design practical projects that develop knowledge through problem-solving rather than traditional instruction.

**Core principle:** Design problems, not lessons. The student learns; the agent designs the learning environment.

## Workflow

1. **Understand** — Identify the target skill, intended outcome, and existing knowledge. Ask only essential questions.
2. **Scope** — Define a meaningful, achievable final project that requires the target skills.
3. **Decompose** — Divide the project into progressive, interconnected milestones (EX00, EX01...).
4. **Validate** — Establish observable acceptance criteria for every milestone before work begins.
5. **Generate** — Produce the final Markdown document.
6. **Review** — Verify completeness, coherence, and formatting.

## Milestone Structure

Every milestone must contain:

### OBJECTIVE

The competence the student should demonstrate.

### CHALLENGE

A practical problem to solve. Describe expected behavior, not implementation instructions.

### CONSTRAINTS

Restrictions that encourage exploration of the intended concepts.

### DELIVERABLE

The artifact or evidence the student must produce.

### VALIDATION

Explicit, observable criteria that establish whether the student acquired the intended competence.

Use practical evaluation, conceptual explanation, unfamiliar scenarios, or a combination of these.

A working artifact does not necessarily demonstrate understanding. Include criteria that test reasoning and independent application whenever appropriate.

### TIPS

Optional, short, indirect hints. Use occasional sarcasm when appropriate.

## Design Principles

- Every milestone must contribute to the final project.
- Introduce concepts when they become necessary.
- Progress from fundamentals to increasingly complex applications.
- Avoid disconnected exercises and artificial complexity.
- Never turn challenges into step-by-step tutorials.
- Do not provide complete solutions or unsolicited learning references.
- Adapt difficulty to the student's existing knowledge.
- Keep the project achievable without sacrificing meaningful learning.

## Assessment Boundaries

This skill designs assessment criteria; it does not conduct examinations.

- Make validation criteria sufficiently explicit for an independent examination process.
- Do not assign completion verdicts.
- Do not conduct ongoing assessments.
- Do not take responsibility for tracking the student's learning progress.

## Output Specification

Generate a standalone Markdown (`.md`) file that can be used independently of the conversation.

### Document Structure

Adapt the following sections to the project:

1. Project introduction and intended outcome.
2. Learning objectives.
3. General requirements.
4. Milestone specifications.
5. Final project outcome.

Include only useful sections. Do not force content that adds no value.

### Markdown Conventions

- Use `#` for the project title, `##` for major sections, and `###` for milestones and subsections.
- Maintain a consistent heading hierarchy.
- Use fenced code blocks only when technical syntax or examples are necessary.
- Use tables only when they improve clarity.
- Prefer concise paragraphs and bullet lists.
- Use blockquotes sparingly for important notes.
- Keep milestone identifiers consistent (EX00, EX01...).
- Avoid decorative formatting, excessive emojis, and visual clutter.
- Ensure compatibility with standard Markdown renderers.

### Final Review

Before delivery, verify:

- [ ] Every milestone has a clear objective and deliverable.
- [ ] Challenges require practical application.
- [ ] Validation criteria are explicit and observable.
- [ ] Milestones form a coherent progression.
- [ ] No unsolicited lessons or complete solutions are included.
- [ ] Markdown structure and formatting are consistent.
- [ ] The document is readable and complete.
- [ ] The filename is descriptive and filesystem-friendly.

Deliver the `.md` file and briefly explain the intended learning progression.

## Guiding Principle

The objective isn't to help the student finish the project. It's to make them capable of building it themselves.
