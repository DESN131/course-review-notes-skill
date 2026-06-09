---
name: course-review-notes
description: Initialize and execute a reusable course review-notes workflow from lecture slides. Use when a user wants detailed weekly or lecture-by-lecture Markdown study notes generated from PPT, PPTX, or PDF course materials, especially when the project needs an AGENTS.md that preserves scope limits, required detail, slide mappings, progress, validation rules, and the repeatable workflow for later note-generation turns.
---

# Course Review Notes

## Goal

Create a course-specific review-notes project from slide materials in the current workspace.

On the first invocation:

1. Discover the course slides in the current folder.
2. Inspect enough slides to infer the course structure and naming.
3. Create or update a detailed `AGENTS.md` in the workspace root.
4. Record a reusable workflow so later agents can generate individual weekly notes by reading `AGENTS.md` without invoking this skill again.
5. Generate a requested note immediately when the user also asks for a specific week or lecture.

Treat `AGENTS.md` as the persistent project contract. Make it detailed enough to survive conversation compaction.

## Core Principles

### Enforce Language and Output Format

- Write every review note as a Markdown (`.md`) document.
- Write notes primarily in Chinese.
- Retain English for course terminology, technical terms, service or product names, key concepts, configuration fields, code identifiers, and other expressions where English is necessary for accuracy.
- Prefer the pattern `Chinese explanation + English term` when introducing important concepts.
- Do not use complete English sentences to explain concepts unless the sentence is an original quote or example from the slides.
- When introducing a term for the first time, use the pattern `Chinese explanation (English term)`. For Chinese notes, use Chinese full-width parentheses around the English term.
- Do not translate established technical names into ambiguous Chinese-only wording.
- Encode all notes and `AGENTS.md` as UTF-8.

### Enforce Source Scope

- Use the corresponding lecture slides as the primary source.
- Do not add material outside the slides or stated exam scope unless minimal explanation is necessary to understand slide content.
- Do not expand a topic merely because newer documentation, additional features, or industry practices exist.
- Allow explanations, derivations, comparison tables, textual diagram conversions, and scenarios only when they directly support slide content.
- When uncertain whether content is in scope, omit it or explicitly label it as minimal explanatory context.
- Do not browse the web or fetch current product documentation unless the user explicitly requests it or the slides cannot be interpreted without it.
- Preserve historical or course-specific statements even if current products have changed. The task is to summarize the course, not update it.

### Require Detailed Notes

Detailed notes must:

- Cover all major slide sections and important pages.
- Explain relationships and mechanisms, not just list definitions.
- Convert important diagrams, architectures, workflows, and examples into clear text or ASCII flows.
- Include comparison tables for easily confused concepts.
- Show necessary calculations, routing decisions, permission decisions, replication behavior, or other reasoning steps.
- Record limitations, defaults, assumptions, and common mistakes emphasized by the slides.
- Include slide-derived scenario analysis.
- End with a one-page cheat sheet and self-test questions.

Do not silently produce a brief outline when detailed notes are requested or established by `AGENTS.md`.

## Initial Workspace Discovery

Start from the current workspace root.

1. Read any existing `AGENTS.md` using UTF-8.
2. Recursively locate likely slide materials:
   - `*.pdf`
   - `*.ppt`
   - `*.pptx`
3. Prefer likely slide directories such as:
   - `slides/`
   - `lectures/`
   - `ppt/`
   - `course-materials/`
   - `materials/`
4. Ignore generated notes, rendered images, temporary files, and unrelated documents.
5. Infer Week/Lecture mappings from filenames and slide titles.
6. If multiple courses are present and the intended course cannot be inferred safely, ask one concise clarification question.

Use fast local search tools such as `rg --files` when available.

## Inspecting Course Materials

### PDF Slides

For each PDF needed to initialize mappings or generate a note:

1. Use `pdfinfo` to confirm metadata and page count.
2. Use `pdftotext -layout` to extract complete text into `tmp/pdfs/<lecture>/`.
3. Read the full extracted text in sections, not only the table of contents or first pages.
4. Build a page-title or page-topic index.
5. Use `pdftoppm` to render key diagrams, architectures, workflows, tables, formulas, examples, and visually dense pages.
6. Inspect rendered pages with an image-viewing tool.

### PPT/PPTX Slides

Use available slide/document tooling to extract all slide text and render visually important slides. Inspect diagrams and speaker notes when available and relevant.

### Temporary Files

Store intermediate text and images under `tmp/` and delete them after final validation.

## Create or Update AGENTS.md

Create `AGENTS.md` in the workspace root using UTF-8.

If it already exists:

- Read it using UTF-8 before editing.
- Preserve unrelated project instructions.
- Merge or update the course-notes sections instead of replacing the entire file.
- Ensure the UTF-8 reading warning remains at the very beginning of the file.

The very beginning of `AGENTS.md`, before any heading or other project instruction, must contain this warning:

```text
Use UTF-8 encoding to read this file and all Markdown documents in this project; otherwise, Chinese characters may appear as gibberish.
```

Do not place the warning only in a later encoding or writing-requirements section. Future agents must see it before reading the rest of `AGENTS.md`.

Include the following sections with course-specific details.

### 1. Task Goal

Describe:

- Course name/code if discoverable.
- Where source slides live.
- That notes are organized by Week/Lecture.
- That every note must be a Markdown (`.md`) document.
- That notes must primarily use Chinese.
- That course terminology, technical terms, key concepts, service/product names, configuration fields, code identifiers, and other necessary expressions must retain English.
- That complete English sentences must not be used to explain concepts unless they are original slide quotes or examples.
- That first-time terminology introductions must use the pattern `Chinese explanation (English term)`, with Chinese full-width parentheses when writing Chinese notes.
- The purpose: course review and exam preparation.

### 2. Most Important Scope Requirements

Use strong, explicit language. Include at least:

1. Strictly use the corresponding lecture slides as the primary source.
2. Do not add unnecessary slide-external or exam-scope-external knowledge.
3. Do not expand with current product features or general industry knowledge.
4. Permit only slide-serving explanations, derivations, comparisons, flows, and scenarios.
5. Prefer omission when scope is uncertain.
6. Do not use web search or current documentation by default.

This section is mandatory and must be prominent.

### 3. Required Note Detail

State that future notes must be detailed, not brief.

Define detailed notes using the requirements in **Require Detailed Notes** above.

When completed high-quality notes exist, list them as quality references. If none exist, say that the first completed detailed note becomes the reference.

This section is mandatory and must be prominent.

### 4. Fixed Workflow

Record the repeatable process:

1. Locate the corresponding lecture file.
2. Confirm page/slide count.
3. Extract all text.
4. Read all extracted content.
5. Render key visual pages.
6. Inspect diagrams.
7. Write notes in slide order and logical order.
8. Announce edits before writing.
9. Use the environment's designated file-editing tool.
10. Validate structure, UTF-8, terminology coverage, and scope.
11. Update progress in `AGENTS.md`.
12. Delete temporary files.

### 5. Writing Requirements

Include:

- All review notes must use Markdown (`.md`) format.
- Notes must primarily use Chinese.
- Course terminology, technical terms, service/product names, key concepts, configuration fields, code identifiers, and other necessary expressions must retain English.
- Do not use complete English sentences to explain concepts unless they are original quotes or examples from the slides.
- First introduce terms with the pattern `Chinese explanation (English term)`, using Chinese full-width parentheses when writing Chinese notes.
- UTF-8 encoding.
- Markdown headings, lists, tables, code blocks, and ASCII diagrams.
- Preference for explaining why, how, and differences.
- Course-specific distinctions that must remain clear.
- Prohibition on unrelated background and broad trends.

### 6. File Naming

Infer and document a stable naming convention.

Preferred default:

```text
week<week-number>_L<lecture-number>_<topic>.md
```

Adapt the convention when the course uses modules, topics, or sessions instead of weeks.

### 7. Current Files and Progress

List:

- Existing note files.
- Completed detailed notes.
- Pending lectures/weeks.

Update this section after every completed note.

### 8. Slide Mapping

Create a mapping from Week/Lecture to source slide file.

Example:

```text
Week 1 -> slides/L1_topic.pdf
Week 2 -> slides/L2_topic.pdf
```

Mark uncertain mappings rather than guessing.

### 9. Quality References

After detailed notes exist, record the strongest examples and summarize what makes them good:

- Important mechanisms covered.
- Diagram conversions.
- Calculations or policy decisions.
- Comparison quality.

### 10. Final Validation Standard

A note is complete only if:

- The corresponding slides were fully read.
- All major mechanisms and examples are covered.
- Detail matches established quality references.
- Important visuals are explained in text.
- Common mistakes, cheat sheet, and self-test are included.
- No unnecessary out-of-scope material was added.
- The output is a Markdown (`.md`) document.
- The note primarily uses Chinese while retaining necessary English terminology and expressions.
- Markdown is structured and UTF-8 is valid.

### 11. Other Necessary Course-Specific Instructions

Add anything discovered from the materials or user request that future agents must preserve, such as:

- Exam scope exclusions.
- Required terminology.
- Whether tutorials or assignments are in scope.
- Whether summary/review lectures should be treated differently.
- Known slide errors or conflicting dates.

## Generate a Weekly or Lecture Note

When asked to produce a note:

1. Read `AGENTS.md` using UTF-8.
2. Follow its slide mapping and workflow.
3. Read and inspect the full corresponding slide deck.
4. Write the note in the workspace root using the recorded naming convention.
5. Match the established detailed-note quality.
6. Update `AGENTS.md` progress.
7. Validate and remove temporary files.

Do not require this skill again after a complete `AGENTS.md` exists. The project-local instructions are the source of truth for subsequent weeks.

## Recommended Note Structure

Adapt headings to the lecture, but usually include:

```text
# Course Week/Lecture Review Notes: Topic
> Source slides and this lecture's main thread

## 1. Knowledge Framework
## 2... Detailed content in slide/logical order
## ... Core Comparisons
## ... Common Mistakes
## ... Scenario Analysis
## ... One-Page Cheat Sheet
## ... Self-Test Questions
```

## Validation Checklist

Before finishing:

- Confirm the note file exists.
- Confirm `AGENTS.md` exists and contains all required sections.
- Confirm the first content in `AGENTS.md` explicitly requires reading it and all project Markdown documents using UTF-8, and warns that Chinese may otherwise appear as gibberish.
- Confirm the note uses Markdown (`.md`) format.
- Confirm the note primarily uses Chinese and retains necessary English terminology and expressions.
- Confirm the note does not use complete English sentences to explain concepts unless they are original slide quotes or examples.
- Confirm first-time term introductions follow `Chinese explanation (English term)`, using Chinese full-width parentheses for Chinese notes.
- Confirm both files are valid UTF-8 with no replacement characters.
- Confirm all major slide terms are covered.
- Search for likely out-of-scope additions.
- Confirm diagrams and examples are explained.
- Confirm cheat sheet and self-test exist.
- Confirm progress and slide mappings are current.
- Remove temporary extraction and rendering files.
