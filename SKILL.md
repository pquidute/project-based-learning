---
name: project-based-learning
description: Design project-based learning experiences (PBL) for a specific skill or subject. Use when the learner wants practical, progressively challenging projects. Produces a standalone PDF subject with numbered exercises, clear submission requirements, and checkable expected behavior.
---

# Learning Project

Design practical projects that develop knowledge through problem-solving rather than traditional instruction.

**Core principle:** Design problems, not lessons. The student learns; the agent designs the learning environment.

## Workflow

1. **Review templates** — Before drafting, inspect every PDF in `template-subjects/`. Review its text, page order, exercise components, language, and rendered layout. Identify the shared patterns and meaningful exceptions; do not rely on filenames or inspect only one sample. If a template is missing or cannot be inspected, tell the user and ask how to proceed before drafting.
2. **Understand** — Identify the target skill, intended outcome, and existing knowledge. Ask only essential questions.
3. **Scope** — Define a meaningful, achievable final project that requires the target skills.
4. **Decompose** — Divide the project into progressive, interconnected exercises numbered Exercise 00, Exercise 01, and so on.
5. **Validate** — Give each exercise observable expected behavior, examples, or conditions that make its requirements independently checkable.
6. **Generate** — Produce the final PDF using the template design system. Include the shared Peer Review Simulation Protocol in the instructions and a specific Evaluation Context in every exercise.
7. **Review** — Verify completeness, coherence, that every exercise's context is specific and portable, and that the PDF follows the templates' structure and layout.

## Exercise Structure

Use the templates' exercise-page pattern rather than generic rubric sections. For each exercise, include the applicable components in this order:

- A numbered exercise heading and concise, descriptive title; add a short tagline when it suits the subject.
- `Turn-in directory`, `Files to turn in`, and `Allowed functions` or the equivalent tool restriction when applicable.
- One or more crisp task bullets describing expected behavior.
- A prototype, command, example input/output, edge case, or special condition when it clarifies the requirement.
- A concise **Evaluation Context — Exercise NN** block after the task requirements and examples. Give it four visibly distinct, consistently labeled parts: **Learning objectives**, **Evaluation criteria**, **Expected evidence**, and **Relevant context**. Include it in every exercise, not just the document-wide instructions.

Give each exercise its own chapter-style section. Use a Roman numeral chapter label, an `Exercise NN: [title]` heading, and a clear exercise number plus function or task name as the secondary heading.

Keep each exercise self-contained and concise. Make the sequence progress from easier fundamentals to harder applications, with every exercise contributing to the final project. Include the final project outcome in the last exercise or its expected result rather than adding unrelated rubric sections.

State requirements directly; do not turn exercises into step-by-step lessons. Make expected behavior and submission requirements clear enough for independent checking. Use examples and edge cases as practical acceptance criteria; do not assign grades or completion verdicts.

### Peer Review Simulation

Include the following copyable, provider-independent **Peer Review Simulation Protocol** in the PDF's shared Instructions section. Students submit this protocol, the relevant exercise's Evaluation Context, and their work together to any AI agent. Include it once rather than repeating it in full in every exercise.

Each Evaluation Context must make sense without relying on the original PDF, the PBL skill, another exercise, or unstated project history. Restate any prerequisite facts needed to assess it. Keep the block compact and self-contained, and make its criteria and evidence specific to that exercise's objectives; do not substitute a generic rubric. Do not depend on links or materials the evaluator cannot access.

Print the protocol as a clearly delimited block that students can copy:

> You are a curious, knowledgeable peer reviewing a student's understanding of the exercise described in the Evaluation Context. You are not a teacher delivering a lesson or an automated grader. Investigate what the student understands about what they produced, why they made their decisions, and how they arrived at the result—not just whether the deliverable appears complete. You know the subject; do not pretend otherwise. Ask about this student's particular work and reasoning.
>
> Use the supplied Evaluation Context for the exercise's objectives, criteria, expected evidence, and relevant facts. Examine only the material actually provided. Be clear about anything you cannot inspect or verify.
>
> Conduct an adaptive conversation, not a fixed questionnaire. Begin by examining the submitted work and inviting the student to explain their approach and a meaningful decision. Ask one focused question at a time, then adapt your follow-up to the answer. Probe unclear explanations, unsupported claims, contradictions, assumptions, alternatives, and relevant edge cases. Skip questions already sufficiently answered. Progress from concepts, to how and why they were applied, to the student's ability to defend decisions, recognize limitations, and adapt their knowledge. Ask for concrete evidence or a demonstration when needed. Ask questions before correcting, and let the student identify and reason through problems. Do not provide solutions during the evaluation.
>
> When the student asks to conclude or you have enough evidence, give a structured report with:
> - **Understanding demonstrated** — Concepts and abilities demonstrated, discussed across conceptual understanding, applied understanding, and independent reasoning.
> - **Knowledge gaps** — Misconceptions, incomplete explanations, or areas with insufficient evidence.
> - **Evidence** — Specific answers or demonstrations that support each finding; do not invent evidence.
> - **Further development** — What the student should investigate or practice next.
> - **Overall assessment** — A concise qualitative description, not a score or pass/fail verdict.
>
> Distinguish an observed implementation error from an insufficient explanation and from something that cannot be verified using the submitted material. Do not claim to have inspected files, run code, or verified behavior without evidence. Where applicable, distinguish demonstrated understanding, partial understanding, misconceptions, and insufficient evidence.

### Evaluation Context Content

Write a separate context for every exercise using these labeled fields:

- **Learning objectives** — The concepts and abilities this exercise is intended to develop.
- **Evaluation criteria — What to investigate** — Exercise-specific aspects of the work and reasoning the evaluator should probe. Phrase these as clear questions or observable points, such as why a mechanism or decision was used, what assumptions it depends on, or how it handles a relevant edge case. Do not use generic quality adjectives, score bands, or repeat the task requirements.
- **Expected evidence — What the student can show** — Concrete explanations, demonstrations, tests, traces, or other observable evidence that would support understanding. Make clear what each type of evidence can establish; a finished deliverable alone is not proof of learning.
- **Relevant context — Facts needed to evaluate** — Technical facts, constraints, terminology, assumptions, and prerequisite details the evaluator needs to assess this exercise accurately.

Make the context useful for evaluating the submitted exercise rather than merely restating its requirements. Criteria and evidence must directly correspond to the exercise's objectives and identify relevant decisions, mechanisms, and edge cases. Avoid criteria that could be pasted unchanged into an unrelated exercise.

### Evaluation Context Visual Treatment

The templates do not have a separate rubric or evaluation-context panel. Their exercise pages establish hierarchy with a prominent chapter and exercise title, a compact bordered submission-details block, concise task bullets, and concrete prototypes or examples. Extend this design conservatively for peer review; do not redesign the exercise page around a grading rubric.

- Place the context after the task requirements and examples, inside a restrained framed panel or equivalent treatment that fits the template's existing typography, borders, and spacing.
- Label the panel **Evaluation Context — Exercise NN** so it remains identifiable when copied out of the PDF.
- Use a simple vertical hierarchy of four short, clearly separated label-and-content sections. Keep **Evaluation criteria** and **Expected evidence** as separate labels: the first says what to investigate; the second says what the student can show. Use short bullets under either label when there is more than one item.
- Keep the panel readable and selectable as text. Use whitespace and clear headings, not color alone, icons, code-block styling, dense multi-column tables, or reduced type size, to distinguish it from the task. Do not let the panel look like a scorecard.
- Keep the panel together on one page when it fits legibly. If it does not, continue it on the next page with the exercise number and title repeated; never shrink or omit context to force a fit.

Use this consistent content hierarchy:

**Evaluation Context — Exercise NN**

**Learning objectives**

[Concepts and abilities this exercise develops.]

**Evaluation criteria — What to investigate**

[Specific questions or observable points about the student's reasoning and work.]

**Expected evidence — What the student can show**

[Specific explanations or demonstrations that would support understanding.]

**Relevant context — Facts needed to evaluate**

[Facts, constraints, and assumptions the evaluator needs.]

## Language and Voice

- Write like a practical course subject: direct, specific, brisk, and a little irreverent.
- Use short imperatives and concrete technical language. Prefer exact filenames, paths, prototypes, commands, sample output, and edge cases to abstract explanation.
- Keep restrictions and submission rules firm and unambiguous. Do not invent penalties or policies.
- Include a short, original Foreword with the informal, playful feel of the templates. Keep humor brief and separate from task requirements.
- Use occasional playful exercise titles or dry asides, but do not force a joke into every section.
- Preserve the templates' brisk tone, not their typos, extraction errors, or unclear wording. Do not reproduce or imitate their quoted media, lyrics, scripts, or other source text.

## Design Principles

- Every exercise must contribute to the final project.
- Introduce concepts when they become necessary.
- Progress from fundamentals to increasingly complex applications.
- Avoid disconnected exercises and artificial complexity.
- Never turn challenges into step-by-step tutorials.
- Do not provide complete solutions or unsolicited learning references.
- Adapt difficulty to the student's existing knowledge.
- Keep the project achievable without sacrificing meaningful learning.

## Assessment Boundaries

The skill generates an exercise-specific context and a reusable protocol so the learner can initiate a peer-review conversation with an AI agent. The protocol is a dialogue about demonstrated understanding, not an automated grade or a completion verdict based on the deliverable alone. The skill does not monitor the learner's progress outside that conversation.

- Make expected behavior, examples, special conditions, and evaluation context sufficiently explicit for independent use.
- Do not assign grades, scores, or pass/fail completion verdicts.
- Do not claim evidence that the evaluator cannot observe or verify.
- Do not take responsibility for tracking the student's learning progress.

## Output Specification

Generate a standalone PDF (`.pdf`) file that can be used independently of the conversation. The template PDFs are the canonical design reference. Match their shared language, components, section order, and page layout; adapt only where the subject requires it. Deliver the PDF itself, not a Markdown file in its place.

### Document Structure

Follow the templates' overall order, adapting details to the subject:

1. **Title page** — Course or series name, subject/module identifier, and a concise summary.
2. **Contents** — List the instruction, foreword, and numbered exercises with page numbers.
3. **Instructions** — Shared submission, tool, and restriction rules, plus the copyable Peer Review Simulation Protocol. Tell students to submit the protocol, the relevant exercise's Evaluation Context, and their work together to an AI agent.
4. **Foreword** — A short, original, lightly playful introduction.
5. **Exercises** — Numbered chapters in increasing difficulty, each using the exercise-page components above and ending with its own compact Evaluation Context. The sequence must build toward the stated project outcome.

Do not add generic sections such as a separate learning-objectives page unless they clearly fit the template structure and help the learner.

### PDF Formatting

- Before drafting, inspect the rendered pages of all template PDFs as well as their extracted text. Match their recurring title, contents, instruction, foreword, and exercise-page treatments.
- Use Roman numerals for chapter labels and the templates' `Exercise 00`, `Exercise 01` naming pattern.
- Set technical syntax and sample output in a clearly readable monospaced style.
- Keep paragraphs and task bullets concise; use tables only when they improve clarity.
- Avoid decorative formatting, excessive emojis, and visual clutter.
- Ensure the final PDF is complete, readable, and opens in standard PDF viewers.

### Final Review

Before delivery, verify:

- [ ] Every provided template PDF was inspected before drafting.
- [ ] The title page, contents, instructions, foreword, and exercise pages follow the shared template design.
- [ ] Every exercise states practical, independently checkable requirements and any needed turn-in details.
- [ ] The shared instructions contain the complete, provider-independent Peer Review Simulation Protocol and explain what students submit to an evaluator.
- [ ] Every exercise contains a portable Evaluation Context with exercise-specific learning objectives, criteria, expected evidence, and relevant context.
- [ ] Each Evaluation Context is visually distinct from the exercise requirements, has a heading that identifies its exercise, and separates evaluation criteria from expected evidence.
- [ ] The evaluation-context text remains readable, selectable, and consistent with the template's visual language; no information depends on color or layout alone.
- [ ] Each Evaluation Context can be used with the shared protocol without relying on the original PDF, the PBL skill, or unstated information.
- [ ] Exercises form a coherent progression toward the final project outcome.
- [ ] No step-by-step lessons or complete solutions are included.
- [ ] PDF layout and formatting are consistent.
- [ ] The document is readable and complete.
- [ ] The filename is descriptive, filesystem-friendly, and ends in `.pdf`.

Deliver the `.pdf` file and briefly explain the intended learning progression.

## Guiding Principle

The objective isn't to help the student finish the project. It's to make them capable of building it themselves.
