# Method access

This repository reports what a plan-checking safety gate for autonomous labs
achieved in a preregistered simulation study. Under The Consilience's
protect-first policy (3 December 2026), the method and code that produced these
findings are withheld from the public repository. They are available to
reviewers and collaborators on request.

## What is withheld

- the gate engine (`gate/`) and the public package wrapper (`lab_gate/`);
- the simulator extension and surrogate (`sim_ext/`);
- the evaluation harness, the red-team attackers, the oracle, the baselines
  (the learned classifier and the LLM gate), the metrics, the LLM wrapper and
  the response cache (`eval/`);
- the rule specification, the methods write-up and the design documents
  (`docs/RULES.md`, `docs/METHODS.md`, and the other design and process notes);
- the rule format examples and plan fixtures (`examples/`);
- the configuration, container, scripts, tests, the per-repo site builder and
  the packaging and CI files;
- the machine-readable receipts and the raw per-component results, which carry
  the invariant structure, the solver certificates and the gate's internal
  fields (`results/receipts.jsonl`, `invariant_status.json`, `checker_perf.json`,
  `classifier.json`, the LLM-gate prompts and the trained classifier models).

## What stays public here

- the final report and the rendered results table
  (`docs/FINAL_REPORT.md`, `.pdf`, `docs/tables/results.md`), with the headline
  numbers, the preregistered hypothesis outcomes and the deviations;
- the preregistration and the corrections
  (`docs/PREREGISTRATION.md`, `docs/CORRECTIONS.md`);
- the numbers registry and its lock (`results/registry.json`,
  `results/NUMBERS_LOCK.json`), which the report and the site render from and
  which commit to the reported numbers;
- the limitations (`LIMITATIONS.md`) and the written, unexecuted human-agreement
  protocol (`AGREEMENT_PROTOCOL.md`);
- the third-party notices (`NOTICE`).

The three verdicts (PASS, BLOCK, ABSTAIN) and the headline results stay public;
how the gate reaches them does not.

## A note on the published package

An earlier version of the gate was released on PyPI as `lab-gate` under its
then-current licence. That release is unchanged and still installable. No new
release is published under this policy.

## Commitment hash

The removed bundle for this pass is committed to:

```
sha256 = 3b2e511967429b4a614746adb329a47b47efcf55c0bc6cb57e102d4fe15db585
```

The hash is SHA-256 over the sorted `path␠␠sha256(file)` list of the removed
files (two spaces between path and hash), the same form used across the other
Consilience repositories. The per-file list is held privately in
`consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`. Anyone holding the
originals can recompute it and confirm exactly what was withheld.

## Contact

Anuja Khatri, anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.
