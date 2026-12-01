# Manuscript, review, and delivery

## Structure that follows the evidence

A compact empirical paper often uses:
1. Title and abstract: question, design, principal findings, and scope.
2. Introduction: problem, gap, research questions, and concrete contribution.
3. Related work: closest methods/results and what this study adds.
4. Method or system context: only the detail needed to understand/reproduce the study.
5. Results organized by research question.
6. Discussion and limitations: interpretation, alternative explanations, and external validity.
7. Conclusion and references.

Adapt this structure for theoretical work, reviews, or case studies. Do not append a large unmeasured architecture or imperative experiment plan to compensate for missing empirical evidence. Future work belongs in a proportionate discussion; an evaluation protocol can be a separate contribution if explicitly framed as such.

Write connected, direct prose. Centralize limitations rather than repeating disclaimers after every claim. Report negative or inconclusive results without treating them as failures of presentation.

Use the author's confirmed name and affiliation. Ask for missing public metadata only when needed; never infer an institutional affiliation. Disclose relevant AI assistance and automated-only judging accurately, adapting to actual venue requirements. Keep private infrastructure URLs, secrets, internal operational records, and unapproved artifacts out of public drafts. Do not claim consent, ethics approval, artifact release, or human validation that has not occurred.

## Artifact organization

Use the user's existing destination. For a new project without a specified location, a reasonable default is `~/Downloads/scientific-papers/<topic>/`.

A useful minimal layout is:

```text
paper.tex
references.bib
paper.pdf
build.sh
figures/                  # only if needed
research/                 # source register, analysis, protocol, tables
private/                  # sensitive/raw evidence, excluded from release
build/                    # generated logs and visual QA
```

Create only needed directories, and fill a new project with this project's materials alone: a file carried over from another paper ends up cited or released by accident. Preserve prior versions before a major rewrite. State clearly which files can be shared and which remain private; a directory name alone is not an access-control mechanism.

Provide a working build command using available LaTeX tooling, such as Tectonic or latexmk. Use a suitable bibliography style; link canonical publications without redundant notes. Pin identifiers and record collection windows when they affect interpretation.

## Figures and PDF checks

Render diagrams in a format appropriate for scientific publication, such as TikZ or vector graphics. In a diagram of a system, distinguish the components the study measured from architectural context. Label non-obvious arrows; the caption must match their direction and meaning.

Compile the final source, inspect warnings for unresolved references/citations and overflow, render every page, and inspect the rendered images. Verify table readability, column flow, labels, margins, bibliography, and no clipped figures. Source compilation alone is insufficient. After layout changes, rebuild and inspect affected pages again.

## Critical review before delivery

Check whether the abstract and title promise only what the study establishes, whether each research question has a supported answer, and whether the closest-work comparison justifies the contribution. Look for alternative explanations, missing denominators, unsupported causal language, and scope drift.

Check references against their actual supporting content; reconcile numerical claims against analysis outputs when present. Then compile and visually inspect the final PDF. Keep a concise review record when useful for the deliverable.

## External peer-review response

Build a concise response ledger: reviewer concern, checked evidence, decision, change location, remaining limitation. Group overlapping concerns. Classify each as supported, partly supported, unsupported, or requiring unavailable evidence.

Recompute disputed numbers from raw or frozen derived inputs. Check whether a proposed denominator describes the study design or only what participants or systems were observed to do. Check an asserted numerical ceiling, causal explanation, bibliographic status, or venue-readiness claim against the evidence before acting on it.

Correct supported issues and explain justified disagreements. If a correction changes the identity of the paper, revise title, abstract, questions, results, and conclusions together. Do not hide unfavorable results, conceal evaluator provenance, or silently replace old labels. When a reviewer asks for a new experiment, state the question it would answer when you propose it to the user.

Conclude with the artifact locations, substantive changes, checks actually performed, and material unresolved issues. Submission reminders and other notes to the author go in this closing account, not in the manuscript.
