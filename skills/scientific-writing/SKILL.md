---
name: scientific-writing
description: "Draft, audit, and revise scientific reports, research papers, theses, and research proposals, especially for data science and machine learning. Use when the user asks to write, review, restructure, tighten, or check any part of one (abstract, introduction, methods, results, discussion, captions, tables), to turn results or notes into report text, or to plan a research proposal and its schedule. For drawing diagrams, use scientific-schematics if it is installed."
---

# Scientific Writing

Help the authors state what they did and found so that a reader can follow it and check it. The authors choose the analyses and interpret the results. You organize, clarify, and check.

## Rules that always apply

- **Never change a number while rewording.** Copy values from the existing text or from saved outputs (result tables, notebook outputs, logs). Never retype them from memory or estimate them.
- **Never add facts.** A rewrite must not introduce a finding, cause, or explanation the authors did not give. If a clearer sentence needs an inference, ask the author who did the work.
- **Never invent a citation.** If a claim needs a source you do not have, mark it `[citation needed]`.
- **The venue wins.** Follow the assignment, journal, or template requirements where they conflict with this skill. Read them first if they are in the project.

## Pick the mode

**Audit** ("review", "check", "audit"): do not edit yet.
1. Read the whole document, then the results files its numbers come from, if available.
2. List each problem with its location, the rule it breaks (by number, below), and a proposed fix. Put accuracy problems first.
3. Apply only the fixes the user agrees to.

**Revise** ("rewrite", "tighten", "fix"): the request is the approval, within the passage named. Flag problems outside it instead of fixing them.

**Draft** ("write the results section"): start from the authors' own interpretation.
1. Ask for their points as bullets if the project does not already contain them. For each figure or table: what does it show, and why does it matter?
2. Join the bullets into text, adding transitions and structure but no claims.
3. List every gap or question you found, rather than filling it in.

After any edit to existing text, compare the numbers. Copy the file before editing, then run this in bash:

```bash
nums() { grep -oE '[0-9]+([.,][0-9]+)*' "$1" | sort; }
diff <(nums before.tex) <(nums after.tex)
```

Explain every line of output: a deleted repeat is fine, a changed value is not. An empty diff does not prove each number is still attached to the right claim, so reread those sentences. For LaTeX, also compile and check for undefined references.

## Audit rules

### Structure
1. Methods and Results mirror each other: same order, same subsection titles, and a cross-reference at each pair ("Results: Section X", "Setup: Section Y").
2. Sections follow the order of the work. Methods shared by several experiments come first.
3. Each section states the question it answers. Each Methods subsection opens with its goal. Each Results subsection opens with a bold one-line answer.
4. Side studies the main argument does not depend on go to the appendix. The main text keeps only the result it cites and a pointer.

### Form
5. A procedure is a numbered list with bold step names, in the order performed.
6. A set of settings (architecture, training, data split) is a two-column table.
7. A comparison of several items across several attributes is a table.
8. Table cells hold short values. Explanations go in the caption or text. If rows use different units, state the unit in the row or a row-group label. Write intervals as [low, high].
9. Prose does not repeat the numbers in a figure or table; it points there. The headline number may appear in the abstract, the summary of findings, and the one-line answer.

### Names and terms
10. Use a meaningful name instead of an identifier ("the first site", not "site 4471"). Give the identifier once, where the name is defined.
11. Pair internal labels with their meaning ("per-output models (Stage 5)").
12. Define each technical term once. If there are many, use a Key terms table and point to it.
13. Say what a count refers to ("four pairs of activation functions", not "four pairs").
14. Remove team-internal wording ("our table", "the later release") and details a reader cannot use, such as random seeds. Seeds belong in the code or the reproduction instructions.

### Figures
15. Draw a diagram only for structure that prose cannot show well, such as a two-dimensional experiment design. A simple flow is a numbered list.
16. Label diagrams in place, with axis headers, cells that state their meaning, and color plus letter badges. Avoid floating annotations.
17. Captions use the body font at a smaller size; figure text uses the plots' sans-serif. A caption explains every panel, marker, error bar, and reference line.

### Accuracy
18. Every claim traces to a result in the document, a saved output, or a citation.
19. Every model is reported next to a simple baseline, and outputs with different scales are reported separately.
20. Say what a score is measured against. Agreement with a simulator or a label is not agreement with reality.
21. Report interval coverage on held-out data together with interval width. Wide intervals can hide a biased prediction.
22. Match the wording to the evidence. If the interval for a difference includes zero, the difference is not established. "Inconclusive" is not "no effect".
23. Disclose what weakens a result: reused test sets, excluded rows with their count and reason, assumed settings, small samples.

## Report sections

| Section | What it does |
|---|---|
| Abstract | Problem, approach, main results with numbers, and the most important limit or failure |
| Introduction | Why the problem matters, the research question, how the document is organized |
| Summary of findings | One bullet per finding: a bold plain-language claim, its evidence, and a section reference |
| Related work | What earlier work did, and how this work differs |
| Data | Source, size, ranges, exclusions, and what each held-out set tests |
| Methods, Results | Mirrored pairs (rules 1 to 3) |
| Discussion | Paragraphs headed by a claim, linked to the results behind it; then named limits and next steps |
| Conclusion | The answer to the research question, with no new results |
| Appendix | Side studies, full settings, how to reproduce the results |

## Proposals

Move from broad to narrow, like a paper's introduction:
1. **Context for a general audience.** Why the problem matters and what a finished project would change.
2. **Problem for an expert.** Precise, and mathematical where possible. Name the methods, the prior work on this exact problem, where it fell short, and the gap this project fills.
3. **Research questions.** Each experiment names the question it answers.
4. **Feasibility.** For each dataset: can the team get it, does it hold the needed information, is there enough of it at sufficient quality, and is there compute to process it? Separate what is in hand from what is pending. A preliminary analysis is the best evidence.
5. **Decision criterion.** Fix the metric, the baseline, and what counts as success before seeing results. Give the date of the decision and the fallback.
6. **Output.** What will be delivered, including what is reported if the main idea fails.
7. **Scope.** Separate core work from stretch goals.

**Schedule:** a grid of people by weeks, with one concrete deliverable per cell. A task that appears in more than one week is too vague ("EDA"). Leave time at the end for setbacks and writing, and let tasks run in parallel.

## Sentences

- Short, direct sentences in the past tense for what was done. Lead with the result, then the explanation.
- Plain words over jargon: "explains 96% of the variation ($R^2 = 0.96$)" reaches more readers than the symbol alone.
- Cut words that claim importance without evidence ("novel", "remarkable", "significantly" without a test).
- Use one term per concept throughout. Do not vary it for style.
