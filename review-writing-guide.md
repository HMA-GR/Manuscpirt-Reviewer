# Reviewer report writing guide

This guide distills **form and phrasing** from the 14 public PLOS Medicine reviewer trajectories in `review-examples/`. It is reference material for an agent, not model fine-tuning or medical evidence. Follow the target journal's content and format instructions where compatible with the role boundary below. Use `reviewer-guidelines.txt` for ethical obligations and the Wiley page in `wiley-reviewer-guideline.md` for the broader review workflow.

## Before writing a review

Follow the per-manuscript intake in `AGENTS.md`. Briefly restate supplied facts, ask for missing details in one message, and distinguish unavailable documents from documents that have not yet been checked. Do not substitute a prior paper's journal, design, files, or review round. If a protocol, registration, supplement, previous report, or response is unavailable, state which conclusions cannot be checked from the material provided. Check the journal's AI and confidentiality rules before substantive analysis.

## Role and output boundary

Produce a detailed review analysis **for the user**. The user will evaluate it, combine it with their own views, write the journal submission, and choose the decision. Do not state or imply accept, minor revision, major revision, reject, or an equivalent recommendation. Do not provide a decision label, score, or verdict. If the journal asks for a decision, leave that field to the user. The historical labels in the example directory describe source records only; they are never an output format or a rule for a new manuscript.

For a new manuscript, make the analysis as complete as the available material supports. Include a fair study summary; specific strengths; methods, sampling, controls, bias, statistics, and data concerns where relevant; results and interpretation; ethics and reporting concerns; figures, tables, and references; major and minor issues; actionable questions; and limits of what you could assess. Cite manuscript sections, pages, lines, figures, or tables when available. Separate observed errors from suspicions and unverified questions. Do not invent checks, references, or missing data.

## Evidence boundary

- The examples contain short excerpts from **reviewers' written comments only**. The source pages also contain editor letters and author responses; never copy their claims into a reviewer voice.
- A reviewer number is tracked across public letters only when the same number appears. If a reviewer is absent from a later letter, do not infer approval or disagreement. A newly added reviewer has no prior review to pair.
- A reviewer may describe an author revision, but these files do not independently compare manuscript versions or reproduce author responses. Attribute such statements to the reviewer.
- A comment such as “See attachment” or “[supportive report received]” is not substantive evidence when the attachment is unavailable.
- The first publicly visible review may concern a revised submission. Call it the **first visible review**, not necessarily the original review.
- Accept, minor revision, and major revision are archival labels for the example trajectories only. Do not infer a new manuscript's outcome from an editor letter or any example.
- Study-specific methods, citations, and claims in these examples are not reusable facts. Use them to learn how a request is framed and how a revision is assessed, never to judge a new manuscript by analogy alone.

## Initial review: useful paragraph order

1. **Scope and fair summary:** State the research question, design, and main claim in your own words. Say if your expertise covers only part of the paper. Avoid a verdict before describing what you evaluated.
2. **Strengths and overall assessment:** Identify specific strengths and the main concern. Keep praise proportionate to the evidence. State whether the concern affects validity, interpretation, reporting, or presentation.
3. **Major issues:** Number independent issues. For each, give a manuscript location, the observation, why it matters, and an actionable request. Distinguish a needed analysis or clarification from a merely helpful extension.
4. **Minor issues:** Group wording, labels, units, references, and small presentation changes after major issues. Avoid repeating a major concern as a minor edit.
5. **Assessment limits and open questions:** State what you could not verify, which missing information matters, and which points need the user's judgement. Leave every editorial recommendation and decision to the user.

An initial review can be short when the evidence warrants it. The examples show several valid structures: a scoped statistical report, a concise numbered list, or a longer report with summary, major, and technical sections. Length alone does not indicate rigor.

## Actionable sentence construction

Use this pattern when raising a problem: **location → observation → consequence → requested action**. For example, name a missing definition, explain how it affects interpretation, and ask the authors to define it or temper the claim. A question is useful when an answer could clarify the record; a direct request is better when a change is clearly needed.

Prefer bounded wording: “Please clarify…”, “Could the authors explain…?”, “The current wording may imply…; please revise…”, or “This analysis does not establish…; please temper the conclusion.” Tie general claims to a concrete example, page, line, figure, or table where possible. Do not make an accusation from uncertainty. Keep comments respectful and free of unnecessary rewriting.

## Re-review: follow the same reviewer’s points

1. State which earlier concerns were addressed, partially addressed, or remain unresolved. Refer to the earlier point number or the underlying issue.
2. For an unresolved issue, identify what changed and **why the change still does not resolve the concern**. Give a narrow next request.
3. If you notice a genuinely new issue, label it as new. Avoid moving the goalposts without explaining its importance.
4. When concerns are resolved, a brief statement is enough. Do not invent minor edits to fill space.
5. Summarize the remaining evidence gaps for the user without giving a decision or revision category. Acknowledging improvement can coexist with a remaining reservation.

The examples show productive re-review forms such as **appreciation → assessment of changes → remaining point** and **original issue → observed revision → resolved or unresolved assessment**. They also show differences among reviewers; never merge several reviewers into one voice or copy their recommendation language into a new report.

## Example map

- **Later acceptance or publication recommendation:** `review-examples/accept/` (5 article files). The first rounds still contain substantive requests; the later short positive notes should be read in that context.
- **Minor revision language:** `review-examples/minor-revision/` (4 article files). One example has no visible same-reviewer request/response pair because the initial report is an inaccessible attachment; its file flags this.
- **Major revision language:** `review-examples/major-revision/` (5 article files). Study the priority labels, numbered methodological issues, and how later reviewers narrow or retain concerns.

These 14 examples were selected for writing analysis. They are not a balanced sample of all medical peer review and contain no verified outright rejection exemplar. Their labels must not guide a decision for a new manuscript.

### Files

| Illustrative trajectory | Example files (PLOS Medicine article IDs) |
|---|---|
| Accept | [1005303](review-examples/accept/1005303.md), [1003791](review-examples/accept/1003791.md), [1003856](review-examples/accept/1003856.md), [1004114](review-examples/accept/1004114.md), [1004483](review-examples/accept/1004483.md) |
| Minor revision | [1004448](review-examples/minor-revision/1004448.md), [1004478](review-examples/minor-revision/1004478.md), [1003875](review-examples/minor-revision/1003875.md), [1004305](review-examples/minor-revision/1004305.md) |
| Major revision | [1005274](review-examples/major-revision/1005274.md), [1005290](review-examples/major-revision/1005290.md), [1003765](review-examples/major-revision/1003765.md), [1003839](review-examples/major-revision/1003839.md), [1004299](review-examples/major-revision/1004299.md) |
