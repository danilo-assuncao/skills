# Evaluation of AI systems

Read only when the study evaluates AI systems or uses model-based scoring. These are optional methodological considerations, not the default design for other fields.

## Task and evidence design

- Identify tasks with determinate answers, insufficient evidence, or missing user parameters. Report completion on relevant opportunities alongside overall outcomes; preserve legitimate alternate outcomes.
- Compare diagnostic subsets to task-matched baselines. Name selected tasks/conditions and selection rationale. Separate live tasks from different controlled subsets.
- Check whether interventions really change inputs: snippets may already contain the full source. Report null interventions, source length, synthetic entities, and limits of realism.
- Separate optional tool use from assigned interventions. Agent-selected actions do not establish a causal explanation for performance differences.
- Record prompts, fixtures, configured model identifiers, tool/software versions, collection dates, settings, and operational failures. Include paid unsuccessful attempts and avoid double-counting provider costs.

## Model-based scoring

Define a rubric for the actual research question. Task completion, appropriate acknowledgment of insufficiency, source attribution, and policy compliance can be separate axes.

Provide independent evaluators identical evidence packets, without unnecessary arm/model labels, other verdicts, or historical outcomes. Log configured model identifiers and settings; cross-family evaluation reduces some shared biases but does not establish independence from common training data or create ground truth.

Use separate sanity controls to detect gross scoring failures. Report their authorship and results; controls do not validate every judgment. Preserve complete verdict vectors, reasons, input/rubric versions, and costs. When the rubric or the inputs change between scoring rounds, reconstruct full judgments or re-evaluate explicitly: a few overridden verdicts laid over scores from the older rubric put two standards in one table.

Report evaluator agreement and direction of disagreement, including exact-model self-preference and verbosity risks when applicable. Do not use majority voting to claim human-validated truth. State plainly when no human adjudication occurred.

Selective audits need sampling-aware reporting. Report error rates within sampled strata and inclusion fractions. Use weighted estimates only when inclusion probabilities and design support them; otherwise show descriptive audit results and uncertainty, not unweighted population corrections. Distinguish rubric changes from stochastic rejudging when both occurred.

## Diagrams of the evaluated system

Show users, input paths, trust boundaries, and return observations where those distinctions support the claim.
