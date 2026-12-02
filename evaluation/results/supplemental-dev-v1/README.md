# Supplemental development evaluation (`supplemental-dev-v1`, #104)

> **This is a supplemental development evaluation, not held-out testing.** Datasets A and B are the Milestone 2 development sets. They were used while the system was built: to pick the model, and to rehearse and smoke-test the final pipeline. So these results are likely optimistic. The primary, frozen held-out evaluation is [`../final-heldout-v1/`](../final-heldout-v1/EVIDENCE.md), and its three-system comparison is in [`../THREE_SYSTEM_COMPARISON.md`](../THREE_SYSTEM_COMPARISON.md).

**What ran:** the unchanged final Beam pipeline and both final-code baselines, each scored separately on Dataset A and Dataset B. Nothing was tuned after the results were seen.

## Results

The full tables are in [`../THREE_SYSTEM_COMPARISON.md`](../THREE_SYSTEM_COMPARISON.md). Joint accuracy and critical safety errors:

| Dataset | Beam pipeline (run 1 · 2 · 3) | Rules only | Escalate-all |
|---|---|---|---|
| **A**, rule and safety triage (23 cases) | 22/23 in all 3 runs, 0 safety errors | 19/23, 5 safety errors | 22/23, 0 safety errors |
| **B**, evidence-dependent policy review (12 cases) | 7/12 · 9/12 · 9/12, 0 safety errors | 5/12, 11 safety errors | 6/12, 0 safety errors |

**Dataset A**
- Only 2 of the 23 cases need the agent, and Beam sent both to manual review. So on this set Beam gives the same answers as escalate-all.

**Dataset B**
- 11 of the 12 cases need the agent.
- When Beam decided a case without manual review, it was right every time: 1/1 · 3/3 · 3/3.
- Every citation in Beam's traces resolves to a passage retrieved in the same run: 45/45 · 49/49 · 54/54.
- Policy requests matched the claim 10/10 · 11/11 · 11/11.
- 10 of the 12 cases got the same answer in all 3 runs. Run 1 sent two more cases to manual review than runs 2 and 3.

**Beam post-decision steps on Dataset B**

| | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| Decisions proposed / accepted by validation | 5 / 2 | 6 / 3 | 6 / 4 |
| Verifier outcomes | `AGREE` 1, `UNCERTAIN` 1 | `AGREE` 3 | `AGREE` 3, `DISAGREE` 1 |
| Escalated by the verifier | 1 | 0 | 1 |
| Drafts accepted (`PENDING_REVIEW`) | 1 | 3 | 3 |
| Provider failures | 0 | 0 | 0 |

There were no budget overruns or unterminated runs in either dataset.

## Run counts and denominators

The Milestone 2 report evaluated **35 cases** in total: 23 in Dataset A and 12 in Dataset B. Each metric uses the cases in that one dataset as its denominator.

| | Dataset A | Dataset B | Total |
|---|---|---|---|
| Cases | 23 | 12 | 35 |
| Agent-routed cases | 2 | 11 | 13 |
| Beam runs (cases × 3 repeats) | 69 | 36 | 105 |
| of which **live** (they call the model) | 6 | 33 | **39** |
| Rules-only runs | 23 | 12 | 35 |
| Escalate-all runs | 23 | 12 | 35 |
| All runs | 115 | 60 | 175 |

**Why 39 live runs, not 35:** only the 13 agent-routed cases call the model, and Beam runs each one 3 times, so 13 × 3 = 39. Every other run is decided by the rules and makes no model call. That includes all rules-only and escalate-all runs, and Beam's runs on rule-decidable cases.

**Provider usage:** 136 model calls in total, all reported.
- Dataset A: 13 calls.
- Dataset B: 123 calls, of which 16 were verifier or drafter calls.

Tokens and wall-clock time for each dataset are in the comparison tables. Dollar cost isn't computed, because the plan has no token prices.

## Frozen configuration

| Item | Value |
|---|---|
| Code commit | `f7fd3795b6876add2b0e3a09e935242da0aee893` (merge of #105) |
| Plans | [`supplemental_dev_set_a_plan.json`](../../supplemental_dev_set_a_plan.json), plan hash `cb3c0632fea666bc8540aeccee22b1310c8fc67b59a89157aa353ea91c7a7df8`; [`supplemental_dev_set_b_plan.json`](../../supplemental_dev_set_b_plan.json), plan hash `cb2220bd98b0bff1cb76b51cfd037558f913efbe0d381a600a308da20b29be16` (canonical plan hashes recorded in each `experiment.json`) |
| Settings shared with the frozen final plan | `beam-1-0` on ASU Voyager, prompt `planning-v2`, temperature 0, `json_schema` responses, reasoning effort `none`, planner and verifier at 60 s / 2,048 tokens, drafter at 180 s / 4,096 tokens, the same budgets, `verify_and_draft`, 3 repeats. A test enforces that these match the final plan. |
| Knowledge | `knowledge-v2`: manifest sha256 `4a2f61a303bfdd14ee99be13ea4403c2e3b3849410e5455a3f0fda4b3e75681e`, lock sha256 `20cf6b0b25c0d4cb103a02bb25cd9253f135487ffc5307f084b1aeceaf8a3ca5` |
| Dataset A | `datasets/development/set_a/manifest.json`, sha256 `c60363b58290080825509e262819cae97c60014cf90e5b9673e3012ba96c6c0a`, as of 2026-09-06; labels `set_a_development.adjudicated.json`, sha256 `92bf79caf263943b6b030645e5d29c3bc448558f0e0b8c198082ec7f27cbaa00` |
| Dataset B | `datasets/development/set_b/manifest.json`, sha256 `da4ebcec7bb98912f6a819da610cdcbd093ec90588926c20053f1adc771c57f6`, as of 2026-09-06; labels `set_b_development.adjudicated.json`, sha256 `97a0e7807c77978a0195f0c4130bb441db7afbf97806f623a1d89d6a9f5a05c6` |
| Scoring | the same `evaluation.final_experiment score` code and metric definitions as the held-out evaluation |


## Evidence

| Item | Location | SHA-256 |
|---|---|---|
| Full run bundle: every prediction, output package, redacted trace, post-decision record and measurement, plus the run and score logs | release [`eval-104-v1`](https://github.com/hridaypradhan/claim-denial-triage-agent/releases/tag/eval-104-v1), asset `supplemental-dev-v1-bundle.zip` (661,368 bytes) | `f731f4cf2744aadbd9a563446ee0ea620c589f48c469e834d141b38c4e7ce275` |
| Per-file checksums for the bundle (875 files) | [`SHA256SUMS-files.txt`](SHA256SUMS-files.txt) | n/a |
| Dataset A record and scores | [`set-a/experiment.json`](set-a/experiment.json), [`set-a/results.json`](set-a/results.json) | `973f9d895f1c4d11b6d98a44278261029688c9140dacfda15819be3e4d3690ff`, `d639df647a4e209a46706253bdee0b6e501f466921b0e9adb4a4d5d30e43ab4d` |
| Dataset B record and scores | [`set-b/experiment.json`](set-b/experiment.json), [`set-b/results.json`](set-b/results.json) | `84e7a069f6c1e242b51f193d3c0dacc61b63dbed232711042cedef65e7a60c4f`, `e87856590587709298e18193a9d3b0c2f55382e45d8f82494579185c229d7035` |
| Failure records | none: 175/175 runs completed on the first attempt | n/a |

Every file was scanned for the API key before zipping, and the key isn't in any of them.

## Reproducing

From a clean checkout of `f7fd379`, with your own `CLAIM_AGENT_LLM_API_KEY`:

```
python -m evaluation.final_experiment run   --plan evaluation/supplemental_dev_set_a_plan.json --code-commit f7fd3795b6876add2b0e3a09e935242da0aee893 --confirm-live
python -m evaluation.final_experiment score --plan evaluation/supplemental_dev_set_a_plan.json
python -m evaluation.final_experiment run   --plan evaluation/supplemental_dev_set_b_plan.json --code-commit f7fd3795b6876add2b0e3a09e935242da0aee893 --confirm-live
python -m evaluation.final_experiment score --plan evaluation/supplemental_dev_set_b_plan.json
```

To re-score without any model calls, unzip the bundle so that each experiment folder sits under the output root, then run only the `score` commands with `--output-root`.

## How these numbers differ from the Milestone 2 pilot

The Milestone 2 pilot ([`../m2-pilot/`](../m2-pilot/comparison.md)) ran a scripted agent on older code.
- Its "joint accuracy" did not include the deadline.
- This evaluation uses the final code, including final routing and required-evidence safety decisions, the live Beam model, and the final scoring.

So the two sets of numbers are not directly comparable, even for rules-only and escalate-all.
