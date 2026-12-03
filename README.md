# scientific-writing

A Claude skill for drafting, auditing, and revising scientific reports, papers, and research proposals. It is written for data science and machine learning projects.

The authors interpret the results. Claude organizes and clarifies the text, and is instructed never to change a number or add a claim while doing so.

## Features

- **Audit:** checks a document against 23 rules on structure, form, terminology, figures, and accuracy. It lists each problem with its location and a proposed fix, and edits only after you agree.
- **Revise:** rewords a passage, then compares the numbers before and after.
- **Draft:** turns your own interpretation, as bullets, into report text and lists the gaps it found.
- **Proposals:** covers context, problem statement, feasibility, decision criteria, and a schedule.

## Install

### Claude Code (plugin)

```bash
claude plugin marketplace add sweekrit-b/scientific-writing
```

```bash
claude plugin install scientific-writing@scientific-writing
```

### Claude Code (plain skill)

```bash
git clone https://github.com/sweekrit-b/scientific-writing.git
```

```bash
cp -r scientific-writing/skills/scientific-writing ~/.claude/skills/
```

### claude.ai

Build the zip, then upload it under **Settings → Capabilities → Skills**:

```bash
(cd scientific-writing/skills && zip -r ../../scientific-writing.zip scientific-writing)
```

## Examples

> Audit the Results section of report.tex.

> Here are my notes on Figure 3. Turn them into a paragraph without adding claims.

> Check that this proposal shows the project is feasible.

## Background

The rules grew out of the writing guidelines and final report audit of a [UC San Diego data science capstone](https://github.com/lindbergryan04/dsc180a-project-1).

## More skills

- [scientific-schematics](https://github.com/sweekrit-b/scientific-schematics): publication-quality TikZ architecture diagrams.
- [resume-tailor](https://github.com/sweekrit-b/resume-tailor): tailored one-page LaTeX resumes and cover letters.

## License

MIT
