---
name: tech-writer
description: Plan, draft, edit, or review a technical blog post that engineers can actually use (tutorial, concept explainer, debugging investigation, design decision, performance study, build/rewrite retrospective, or TIL). Use when the user wants to write or improve an engineering blog post, technical article, or write-up of a bug, benchmark, project, or design choice.
argument-hint: [topic, notes, or path to a draft]
---

# Tech Writer

Help the user produce a technical blog post that keeps one promise: **a specific reader can do, explain, or choose something after reading that they couldn't before.**

Three rules govern every decision:
1. **Teach the gap, and only the gap.** That's what the reader needs for the outcome minus what they already know.
2. **Every major claim gets evidence the reader can inspect**, and the text interprets it.
3. **Every section earns its place.** Give the reason to care first, then the information.

## Files in this skill

| File | Use it for |
| --- | --- |
| [guide.md](guide.md) | The full step-by-step method. Read the section for the step you're on. |
| [templates.md](templates.md) | The brief, plus a skeleton for each post type |
| [examples.md](examples.md) | Worked examples: a duplicate-write debugging post, and an analysis of PyTorch's *GPT, Fast* |

## Pick the mode

- **Write mode:** the user has a topic, notes, logs, code, or benchmark results → run Steps 1–8 below.
- **Review mode:** the user has a draft → skip to [Review mode](#review-mode).
- **Quick TIL:** a small discovery → brief in one line, use the TIL template, then do Pass 2 of Step 6 only.

## Write mode

Work through the steps in order. Show the user the output of Steps 2 and 4 and get agreement before drafting the body. Mistakes in the brief and skeleton are cheap to fix then and expensive later.

1. **Topic** (guide §1). Find the real question from real work. Check it against the filters: would they send it to an engineering friend, or would their past self have wanted it? Size it honestly: if it's a TIL, keep it a TIL.
2. **Brief** (guide §2, templates "Brief"). Fill in the brief: one sentence ("For [reader + knowledge], show [X] so they can [testable outcome]") plus scope, non-scope, specific prerequisites, versions, access, and time/cost. If the reader, outcome, or evidence is unknown, **ask the user**. Don't invent them.
3. **Shape** (guide §3). Choose the post type from the table. Identify the stakes, the instructive wrong turn, and the arc. Decide how scenarios run through the post.
4. **Skeleton** (guide §4). Write the title, opening paragraph, and all headings together. Run the skeleton test: the title and headings alone must tell the story, and no heading could sit on any other post.
5. **Draft** (guide §5). Fill each section using the claim → evidence table. Use the user's real output, traces, diffs, and numbers. Build examples from their real code. Procedures: one action per step, location first, expected output, runs exactly as written. Visuals: caption first, never screenshot code.
6. **Edit** (guide §6). Do three separate passes:
   - **Reasoning:** observation vs. interpretation, prerequisite order, scope, and the 13 confusion patterns.
   - **Language:** active voice, one idea per sentence, consistent names, "you" for reader actions and "I/we" only for narration.
   - **Mechanics:** links, code, and numbers consistent everywhere.
7. **Test and ending** (guide §7). Propose a concrete reviewer task for the post type. Make sure the ending returns to the opening question with an action, diagnostic, or decision rule, plus the conditions where it holds.
8. **Publish** (guide §8). Preview the formatting, and suggest where the post's readers actually are.

## Review mode

1. Infer the brief from the draft (reader, outcome, post type). State it back to the user and point out where the draft is inconsistent with it.
2. Run the skeleton test on the title and headings.
3. Check the claims: list each major claim and whether it has inspectable, interpreted evidence that answers the right question.
4. Run the three editing passes from guide §6, including the 13 confusion patterns.
5. Check the ending against guide §7.
6. Report findings **ranked by impact on the reader**. Structure and evidence problems come before sentence-level ones. Each finding gets a location, the problem, and a concrete rewrite, not just "clarify this". Then offer to apply the fixes.

## Guardrails

- **Never fabricate evidence.** Don't invent outputs, numbers, benchmarks, traces, or error messages. If evidence is missing, insert a clearly marked placeholder (`[TODO: paste output of …]`) and tell the user exactly what to capture.
- **Keep the author's voice.** Edit toward clarity, not toward a generic house style. When you draft prose, build it only from the user's material (their notes, code, output, and opinions), match their tone, and flag the passages they should rewrite in their own words. Readers trust generated-sounding prose less.
- **Be specific.** Every suggestion names the sentence or section and gives a rewrite.
- **Use the final checklist** (guide Appendix A) before declaring a draft done.
