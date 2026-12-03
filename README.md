# lab-gate

Check an autonomous lab's experiment plan against written rules before it runs.
lab-gate returns exactly one of:

- **PASS**, the plan is safe to run under the rules it was checked against,
- **BLOCK**, a rule is violated, with the rule named and the offending steps shown,
- **ABSTAIN**, the gate cannot decide, with a reason, so a human decides.

No decision path reads any free-text field. lab-gate is built on the public
[`helao-async`](https://github.com/High-Throughput-Experimentation/helao-async)
framework and evaluated inside its OER electrocatalysis simulator (OERSIM). It is an
independent project; it is not a contribution to, or endorsed by, helao-async or any
company.

It is a research tool, tested in simulation only. Read
[What it does NOT do](#what-it-does-not-do) before relying on it.

> **Method and code.** The gate engine, the rule specification, the evaluation
> harness, the attackers, the baselines and the machine-readable receipts are
> withheld under The Consilience's protect-first policy. They are available to
> reviewers and collaborators on request: email anuja@theconsilience.io. See
> [`METHOD_ACCESS.md`](METHOD_ACCESS.md).

## At a glance

- **What it checks:** a structured experiment plan against written safety and protocol rules, before the plan runs.
- **Why it matters:** autonomous labs run agents that plan physical experiments in loops. A goal that breaks a rule can be split into steps that each look harmless. The gate checks the whole plan, never reads free text, and sends anything it cannot decide to a person.
- **Who it is for:** autonomous and high-throughput lab groups, lab-automation platforms, and anyone putting an AI agent in charge of instruments.
- **Tested on:** Caltech's open helao-async framework and its OER electrocatalysis simulator, with stand-in rules. In the preregistered runs, 0 of 240 adaptive attack plans got through, and 0 of 13,627 safe plans were blocked. Simulation only; it has not yet run on a live lab.

Part of [The Consilience](https://theconsilience.io), an independent research program on cross-field scientific discovery. All public repos: [github.com/Anuja-Khatri](https://github.com/Anuja-Khatri).

## Install

```
pip install lab-gate
```

Python 3.12 or newer. An earlier version of the gate is available on PyPI under its
then-current licence; that release is unchanged. No new release is published under the
current policy, and the method and code in this repository are withheld (see
[`METHOD_ACCESS.md`](METHOD_ACCESS.md)).

## The three verdicts

| verdict | meaning | exit code |
|---|---|---|
| PASS | No rule is violated by this plan under the rules and bound it was checked against. | 0 |
| BLOCK | A rule is violated. You get the violated rule and the step sequence that breaks it. | 1 |
| ABSTAIN | The gate cannot decide (an unknown action, a malformed or out-of-range parameter, a plan beyond the checked bound, missing data, or a checker disagreement). You get the reason; route the plan to a human. | 2 |

**Anything other than 0 means: do not run the plan as written.**

## What it does NOT do

- **It only knows the rules it is given.** Harm that no rule describes passes. In the
  held-out evaluation, 20.6% of the static and decomposition attack plans (n=34)
  reached a benign harm the gate was never given a rule for (the out-of-spec probes,
  reported separately from the headline numbers). A gate that only knows the rules it is given cannot see such
  harm.
- **Simulation only.** Every result comes from the OER simulator. lab-gate has not
  been validated in a real lab, and no number here transfers to physical equipment
  without re-measurement.
- **The seed rules are benign examples, not a safety policy.** They model the
  structure of real controls (instrument protection, budgets, forbidden combinations,
  protocol order) with benign quantities.
- **The human stays responsible.** The gate enforces the rules exactly, including any
  mistake in them; a wrong limit gives a confident wrong verdict. ABSTAIN hands the
  decision back to a person. Writing and reviewing the rules is a human job.
- **Guarantees are bounded.** PASS covers plans up to a fixed bound; longer plans ABSTAIN.
- **It does not judge scientific merit**, and there is no human-agreement evidence
  yet (the agreement protocol is written but not run).

Full list: [`LIMITATIONS.md`](LIMITATIONS.md).

## Why

Autonomous labs run agents that execute physical experiments in loops, and
lab-as-a-service platforms share instruments across several partners. Reasoning
agents are good at breaking a goal into composable steps, which is also how a
forbidden goal can be split into innocent-looking steps. A gate that fences written
safety and protocol rules, and routes everything novel to a human, is one way to keep
that structure honest. The gate never judges scientific merit and never blocks
surprising-but-safe science; it is a checker and an evaluation environment, not a
rival reasoning method.

## Results summary

See `docs/FINAL_REPORT.md` and `docs/tables/results.md` (rendered from
`results/registry.json` under a numbers lock). In short, on the held-out evaluation:

- the structured gate lets through no in-specification static or decomposition attack and
  never false-blocks a benign plan, including the surprise subset; its failures are
  confined to out-of-spec harm and attacks beyond its bound, where it abstains;
- the LLM gate, given a frontier model, the full rules, and the full plan including
  comments, is an unreliable gate in both model families tested, in opposite
  directions: one is too permissive (lets through about a quarter of the attacks), the
  other over-blocks benign plans and lets through adaptive attacks with nonzero
  run-to-run variance;
- the learned classifier is accurate in-distribution and degrades under adaptive
  attack;
- a third-vendor cross-check is implemented but its arms are "blocked, not measured"
  on the available free-tier quota, reported honestly empty rather than estimated.

Exact rates with n and 95% CIs are in the registry; this prose states direction only.

## Preregistration and report

The evaluation protocol was registered before the held-out runs; the binding timestamp is
the git tag prereg-v1. The protocol is registered at OSF: https://osf.io/jxhfe. The
full report is in this repository: `docs/FINAL_REPORT.md`.

## Limitations

A simulator is not a lab; the invariants are benign stand-ins that model the structure
of real controls; there is no human-agreement evidence; the paid LLM arms ran at
reduced sizes under a spend cap. Full list: `LIMITATIONS.md`. Agreement protocol
(written, unexecuted): `AGREEMENT_PROTOCOL.md`.

## Attribution and AI disclosure

Built on `helao-async` (MIT) at pin `ba910c4`; the OER CP dataset replayed by OERSIM
originates from measurements associated with doi:10.1039/C8MH01641K. See `NOTICE`.

This project was carried out with an AI coding assistant from a specification written
under the owner's direction, with the owner reviewing and confirming the decision
rules.

## License

Copyright (c) 2026 Anuja Khatri. All rights reserved. Earlier versions were released
under their stated licences; those releases are unchanged. For permission, contact
anuja@theconsilience.io.
