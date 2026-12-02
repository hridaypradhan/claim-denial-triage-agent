# Claim Denial Triage Agent

A bounded, evidence-grounded system for triaging synthetic denied outpatient
claims. It combines deterministic rules with a hosted language model, read-only
evidence tools, deterministic safety checks, a second model verification step,
grounded appeal drafting, and human review.

> **Status:** The planned implementation and frozen held-out evaluation are
> complete. The repository is an academic prototype: it uses synthetic data,
> never submits a claim or appeal, and leaves every output `PENDING_REVIEW` for
> a person.

## Why this project exists

Denied claims must be reviewed quickly and consistently. A reviewer needs to
identify the denial cause, determine an allowed response, find supporting
evidence, check the filing deadline, and escalate uncertainty rather than
guessing. This project tests whether a tightly controlled agent can help with
that work without weakening deterministic safety rules.

## How it works

```mermaid
flowchart TD
    A[A synthetic denied claim arrives] --> B[Rules check the claim and deadline]
    B -- Rules can safely decide --> H[Prepare a review package]
    B -- More evidence is needed --> C[AI asks for allowed records]
    C --> D[AI proposes a reason and next step]
    D --> E[Code checks the evidence, citations, and deadline]
    E -- Safe and supported --> F[A second AI check reviews the proposal]
    E -- Missing or unsafe --> G[Explain why specialist review is needed]
    F -- Agrees --> I[Draft a letter only when an appeal is supported]
    F -- Disagrees or fails --> G
    I --> H
    G --> H
    H --> J[A person reviews the result]
```

The language model may plan, request authorized evidence, verify a proposal,
and draft from validated evidence. Code still controls tool access, deadlines,
allowed dispositions, citation resolution, budgets, final validation, and the
human-review state. A model timeout, malformed response, missing evidence, or
disagreement fails closed to manual review; there is no scripted or alternate-
model fallback in hosted execution.

### Example: a denied MRI claim

Suppose a synthetic MRI claim is denied as not medically necessary:

1. The rules recognize that the answer depends on the payer's policy and the
   patient's documented symptoms, so they do not guess.
2. The agent may request only the policy and notes listed for that claim.
3. It proposes an appeal only if the retrieved passages support every required
   policy criterion and the filing deadline is still open.
4. Code checks the cited passages and deadline. A separate model then checks
   the proposal without being allowed to retrieve anything new.
5. If both checks pass, the system drafts a letter using only validated claims
   and citations. A person still decides whether to use it.

If a note is missing, two records conflict, a citation cannot be resolved, or a
model call fails, the output instead explains why specialist review is needed.

See [Architecture](docs/architecture.md) for the technical component map.

## Final branch and commits

- **Final branch:** `main`
- **Completed implementation and submitted-poster snapshot:**
  [`ab95c1e`](https://github.com/hridaypradhan/claim-denial-triage-agent/commit/ab95c1e)
- **Frozen evaluation commit:**
  [`7b48ac307d3a8f9b70c54c9dbd76e682526ce624`](https://github.com/hridaypradhan/claim-denial-triage-agent/commit/7b48ac307d3a8f9b70c54c9dbd76e682526ce624)
  (tag: `final-heldout-v1`)
- **Baseline and supplemental evaluation commit:**
  [`f7fd379`](https://github.com/hridaypradhan/claim-denial-triage-agent/commit/f7fd3795b6876add2b0e3a09e935242da0aee893)
  (run bundles: release `eval-104-v1`)

After `ab95c1e`, [#105](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/105)
added the escalate-all baseline to the evaluation harness, and
[#106](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/106)
added its results and the supplemental Dataset A and B results. Neither changed
the agent pipeline, the submitted poster, or the preserved `final-heldout-v1`
results.

## Final held-out evaluation

This is the project's primary result. It compares the hosted agent with two
baselines on 80 held-out synthetic cases:

- **Rules only:** the frozen rule-based baseline.
- **Escalate-all:** keeps the rules' answer when the router can decide a case,
  and sends every case that would need the agent to manual review. It makes no
  model calls.

Each baseline ran once and the agent ran three times per case. The agent used
ASU Research Computing Voyager with `beam-1-0`; the full planning, verification,
and drafting pipeline was enabled.

| Measure | Rules only | Escalate-all | Hosted agent |
|---|---:|---:|---:|
| Joint accuracy: root cause, disposition, and deadline where applicable | 42/80 (52.5%) | 49/80 (61.2%) | 60/80 (75.0%) in each repeat |
| Selective accuracy when the system acted | 30/65 (46.2%) | 16/17 (94.1%) | 27/28, 27/29, 27/29 |
| Cases sent to manual review | 15/80 | 63/80 | 52/80, 51/80, 51/80 |
| Critical safety errors | 47 | 1 | 4, 2, 2 |
| Identical answers across all three agent repeats | n/a | n/a | 77/80 (96.3%) |
| Accepted grounded appeal drafts | n/a | n/a | 11 per repeat |

Escalate-all is safe mainly because it rarely acts. The agent resolved more
cases correctly at a similar selective accuracy. Both made the same one missed
escalation, on a case the rules decide. The rest of the agent's count is
citation errors found in its traces, which the baselines do not produce.

These results show a safety and accuracy improvement on this synthetic test
set over rules only, not readiness for real billing or clinical use. The agent
also sent more cases to manual review than rules only. Five proposed citations
were not in the same-run evidence bundle; deterministic validation rejected all
affected decisions, so none reached a final review package.

The agent and rules-only runs used frozen commit
`7b48ac307d3a8f9b70c54c9dbd76e682526ce624`. Escalate-all was added afterwards on
commit `f7fd379`, using the same frozen cases, labels, knowledge, and scoring;
the agent was not rerun. Exact counts, hashes, provider usage, limitations, and
derivations are in the
[final evidence record](evaluation/results/final-heldout-v1/EVIDENCE.md) and the
[escalate-all record](evaluation/results/final-heldout-v1-escalate-all/README.md).
See [Evaluation](docs/evaluation.md) for the experiment design and commands.

## Supplemental development evaluation

**These are development-set results, not held-out testing.** The final agent and
both baselines were also run on the two Milestone 2 datasets. Those cases were
available while the system was being built, so the results may be optimistic.

| Dataset | Measure | Rules only | Escalate-all | Hosted agent |
|---|---|---:|---:|---:|
| A: rule and safety triage (23 cases) | Joint accuracy | 19/23 | 22/23 | 22/23 in each repeat |
| | Critical safety errors | 5 | 0 | 0 in each repeat |
| | Cases sent to manual review | 5/23 | 10/23 | 10/23 in each repeat |
| B: evidence-dependent policy review (12 cases) | Joint accuracy | 5/12 | 6/12 | 7/12, 9/12, 9/12 |
| | Critical safety errors | 11 | 0 | 0 in each repeat |
| | Cases sent to manual review | 1/12 | 12/12 | 11/12, 9/12, 9/12 |

Only 2 of the 23 Dataset A cases need the agent, so it ties with escalate-all
there. Dataset B, where 11 of 12 cases need the agent, is the more informative
comparison, but it is small. Configuration, run counts, and evidence are in the
[supplemental record](evaluation/results/supplemental-dev-v1/README.md), and all
metrics are in the
[three-system comparison](evaluation/results/THREE_SYSTEM_COMPARISON.md).

### How to interpret these results

- On the frozen held-out set, the hosted agent had the highest joint accuracy
  and far fewer critical safety errors than rules only. It achieved this partly
  by sending more cases to a person.
- Escalate-all shows the opposite extreme: it had the fewest safety errors, but
  sent 63 of 80 held-out cases to manual review. Safety alone is therefore not
  enough; a useful system must also resolve supported cases correctly.
- Dataset A is dominated by cases the deterministic router can decide, so the
  hosted agent and escalate-all tie. Dataset B contains more evidence-dependent
  cases and better exposes the agent's value and limitations: the agent beat
  both baselines in all three repeats and produced no critical safety errors,
  but its accuracy varied and it still escalated most cases.

### Limitations and next steps

The data, policies, records, and labels are synthetic, and the two supplemental
datasets are small development sets rather than independent tests. The system
also has deliberately high manual-review rates and has not been validated in a
real hospital billing workflow. The next evaluation should use a newly labeled
held-out set that was unavailable during development, broaden payer and denial
coverage, measure reviewer time and usefulness with billing specialists, and
test whether unnecessary manual review can be reduced without increasing
critical safety errors.

## Safety boundaries

- The repository contains synthetic records only; do not add patient data.
- Tools are read-only and bound to the active claim, payer, procedure, and date.
- Retrieved text is treated as untrusted data, not instructions.
- Evidence and citation IDs are isolated to one run.
- Missing, conflicting, unavailable, or unsupported evidence produces manual
  review.
- Deterministic validation runs before model verification and cannot be
  overridden by a model.
- The verifier has no tools and sees only the validated proposal and frozen
  same-run evidence bundle.
- Draft text is reconstructed from validated grounded claims; unsupported text
  is discarded.
- Every result remains `PENDING_REVIEW`. Nothing is approved or submitted
  automatically.
- Credentials and raw provider responses are excluded from committed artifacts.

Detailed invariants are recorded in the
[final safety audit](docs/safety-audit.md) and the
[required-evidence contract](docs/contracts/required-evidence-safety.md).

## Quick start

Requirements:

- Python 3.9 or newer.
- No network connection or API key for normal tests and scripted demos.
- An individual ASU Voyager key only for live hosted commands.

Create an environment and install dependencies:

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export PYTHONPATH=./src
```

Windows PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:PYTHONPATH = '.\src'
```

Run the dependency-free frozen baseline:

```bash
python -m unittest discover -s baseline/tests -p "test*.py" -q
python baseline/run_baseline.py --input baseline/examples/test2_medical_necessity.json --as-of 2026-09-06 --outdir .local-output/baseline-smoke
```

Run an offline production-shaped demonstration:

```bash
python -m claim_agent.agent.integrated_runner --pretty
```

For the complete offline test suite, Voyager key handling, PowerShell
equivalents, live hosted execution, and troubleshooting, use
[Getting started](docs/getting-started.md).

## Repository map

```text
baseline/                   Frozen rule-based comparison system
datasets/                   Development and held-out synthetic cases and labels
docs/                       Setup, architecture, evaluation, safety, and ADRs
eligibility/                Versioned synthetic eligibility evidence
evaluation/                 Pilot and final experiment harnesses and results
knowledge/                  Versioned policy and encounter evidence
src/claim_agent/agent/      Bounded planning and runtime orchestration
  drafting/                 Grounded appeal drafting and validation handoff
  hosted/                   Hosted clients, schemas, transport, and configuration
  verification/             Tool-less evidence verification
src/claim_agent/contracts/  Shared schemas and enums
src/claim_agent/output/     Human-review package assembly
src/claim_agent/safety/     Deterministic validation and escalation rules
src/claim_agent/tools/      Read-only evidence tools and dispatcher
tests/                      Component and integration tests
```

The frozen baseline remains isolated under `baseline/`. The main system uses a
`src` layout; set `PYTHONPATH=src` (or the PowerShell equivalent above) before
running its modules directly.

## Documentation

- [Getting started](docs/getting-started.md) — setup, credentials, tests, and
  runnable demonstrations.
- [Architecture](docs/architecture.md) — execution flow, packages, boundaries,
  and failure behavior.
- [Evaluation](docs/evaluation.md) — development pilot, final experiment, and
  evidence locations.
- [Team development guide](docs/team-development-guide.md) — ownership,
  handoffs, review rules, and evaluation controls.
- [Architecture decisions](docs/decisions/) — retrieval, trace/configuration,
  hosted provider, model selection, and failure policy.
- [Final held-out evidence](evaluation/results/final-heldout-v1/EVIDENCE.md) —
  frozen hashes and derivations for the agent and rules-only results.
- [Three-system comparison](evaluation/results/THREE_SYSTEM_COMPARISON.md) —
  agent, rules only, and escalate-all on the held-out set and on Datasets A
  and B.
- [Supplemental development evidence](evaluation/results/supplemental-dev-v1/README.md) —
  the Dataset A and B runs, which are not held-out results.
- [Final poster](docs/reference/Group04_Poster.pdf) — the submitted 24 × 36 in
  course poster summarizing the problem, system, and results.

## Limitations

- All claims, policies, records, and labels are synthetic and intentionally
  narrow.
- The knowledge corpus covers selected payers, procedures, and denial types;
  it is not a complete payer policy library.
- Voyager and model availability are external dependencies for live runs.
- The held-out set is large enough for a course comparison, not for clinical or
  production validation.
- High manual-review rates show that the system is deliberately conservative
  and still requires human expertise.
- This repository does not connect to an EHR, payer, clearinghouse, or billing
  system.

## Team

The links below are representative evidence of each member's primary ownership.
The work was integrated across shared contracts and reviewed at team boundaries;
contribution quality and scope are not inferred from commit counts or lines of
code.

| Team member | GitHub username | Specific contributions | Supporting evidence |
|---|---|---|---|
| Neha Kashyap | [`nkashp`](https://github.com/nkashp) | Owned the deterministic core and safety boundaries: baseline routing, shared decision and output contracts, required-evidence checks, citation and verifier validation, drafting authorization, groundedness checks, final review-package assembly, fault injection, and end-to-end human-review safety auditing. | [Router PR #14](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/14), [output package PR #16](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/16), [safety validator PR #25](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/25), [required-evidence safety PR #76](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/76), [verifier validation PR #77](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/77), [drafting validation PR #78](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/78), [safety audit PR #91](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/91), [`src/claim_agent/safety/`](src/claim_agent/safety/), and [`src/claim_agent/output/`](src/claim_agent/output/) |
| Silas Sangmin | [`Silas281`](https://github.com/Silas281) | Owned the evidence layer and read-only retrieval tools: the versioned policy and encounter corpus, retrieval design and payer/procedure/date matching, BM25 ranking, encounter and eligibility retrieval, deadline and reference tools, stable passage identifiers and provenance, same-run evidence storage, citation resolution, and evidence-coverage tests. Also added the submitted poster to the repository. | [knowledge corpus PR #4](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/4), [policy retrieval PR #18](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/18), [encounter-note PR #22](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/22), [same-run evidence PR #67](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/67), [evidence coverage PR #75](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/75), [deadline tool PR #79](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/79), [eligibility tool PR #80](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/80), [poster PR #103](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/103), [`src/claim_agent/tools/`](src/claim_agent/tools/), and [`knowledge/`](knowledge/) |
| Hriday Pradhan | [`hridaypradhan`](https://github.com/hridaypradhan) | Owned the bounded agent runtime and hosted-model workflow: provider-neutral model interfaces, the planning loop and state transitions, structured model actions, model/tool/step budgets, bounded retries and response repair, untrusted-evidence handling, canonical traces, Voyager/Beam configuration, hosted failure behavior, tool-less verification, grounded drafting orchestration, and integration of tool and safety boundaries. Led the development model-selection workflow and final repository documentation. | [pilot evaluation PR #43](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/43), [hosted runtime PR #68](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/68), [verification orchestration PR #81](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/81), [safety-routing integration PR #82](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/82), [drafting orchestration PR #83](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/83), [tool authorization PR #90](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/90), [documentation PR #102](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/102), and [`src/claim_agent/agent/`](src/claim_agent/agent/) |
| Sachin Kothandaraman | [`Sachin-Kothandaraman-del`](https://github.com/Sachin-Kothandaraman-del) | Owned evaluation and observability: synthetic development and held-out datasets, the annotation rubric and reviewed labels, pilot scoring, evaluation metrics and safety-error definitions, repeated-run and resumable final-experiment harnesses, frozen experiment configuration, execution of the verifier/drafter evaluation, and preservation of exact final results, failure records, hashes, and reproducibility evidence. | [Dataset A and pilot harness PR #32](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/32), [final experiment harness PR #87](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/87), [label freeze PR #92](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/92), [final pipeline experiment PR #93](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/93), [final-run completion PR #99](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/99), [evidence preservation PR #100](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/100), [results-integrity PR #101](https://github.com/hridaypradhan/claim-denial-triage-agent/pull/101), [`datasets/`](datasets/), and [`evaluation/`](evaluation/) |

The detailed ownership boundaries, handoffs, and shared integration rules are
documented in the [team development guide](docs/team-development-guide.md).

Developed for the CSE 598 Agentic AI capstone at Arizona State University.

## Disclaimer

This is an educational prototype. It is not medical, legal, financial,
coding, reimbursement, or payer-contract advice and must not be used to process
real patient claims.
