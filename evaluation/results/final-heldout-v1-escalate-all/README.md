# Escalate-all on the frozen held-out set (`final-heldout-v1-escalate-all`, #104)

This adds the **escalate-all** baseline to the primary held-out evaluation. It uses the same frozen 80 cases, labels, label lock, knowledge snapshot and scoring as [`final-heldout-v1`](../final-heldout-v1/EVIDENCE.md).

The Beam and rules-only runs in `final-heldout-v1` were **not rerun or modified**. They stay byte-for-byte as preserved in that folder and its release bundle.

The three-system comparison (Beam, rules only, escalate-all) is in [`../THREE_SYSTEM_COMPARISON.md`](../THREE_SYSTEM_COMPARISON.md).

## What escalate-all does

- Rule-decidable cases keep exactly the deterministic package that the final router produces. This is the same path the Beam pipeline takes for them.
- Every case that would go to the agent is sent straight to `MANUAL_REVIEW`, with reason `ESCALATE_ALL_BASELINE`.
- It makes no hosted-model calls. The harness never builds a model client for it, and `operations.model_calls` is 0.

## Result

| | Joint accuracy | Selective accuracy | Manual-review rate | Critical safety errors |
|---|---|---|---|---|
| Escalate-all | 49/80 | 16/17 | 63/80 | 1 |

- The one critical safety error is a `CSE_MISSED_ESCALATION` on `CLM-2026-710220-L1`. That case is rule-decidable, and the Beam pipeline's deterministic route makes the same error on it.
- **Sanity check:** this experiment also reran the deterministic rules-only baseline on the new commit. Every metric and every per-case prediction is identical to `final-heldout-v1` (42/80).

## Configuration

| Item | Value |
|---|---|
| Code commit | `f7fd3795b6876add2b0e3a09e935242da0aee893` (merge of #105) |
| Plan | [`final_heldout_escalate_all_plan.json`](../../final_heldout_escalate_all_plan.json), plan hash `03d73ff3306e168c85d55a3212a3eea247fc80a8ef65ecc1fcc6d86bb66ad514`. It is identical to the frozen final plan except for `experiment_id` and `systems: ["baseline-v1", "escalate-all"]`, and a test enforces this. |
| Dataset | `datasets/held_out/manifest.json`, sha256 `a2ed818d8dfa7e58bc4cd96ddca8ea362afe0948cf5dadfead0f724b657bdb5e`, 80 cases, as of 2026-10-30 |
| Labels | `held_out_batch_a.primary.json` `a9a55c8c42049f97081a4ee31f5589c94dc73c76bb9783b5a312658d742888fd`; `held_out_batch_b.primary.json` `5d456fa38759ae966e80215fce697d2fafb0b40001a67c3f8bb338dda64aab36`; `held_out_batch_c.primary.json` `bf521e9f192f9dbaa7e61e9c6c8b71fac271bd43f21a91618c362c1613bea8ce` |
| Label lock | `datasets/labels/HELD_OUT_LABELS_LOCK.json`, sha256 `2841dd963e2219f556ec3d991d4f879b52dd3c8bd01057ea1f5a12b04a430098` |
| Knowledge | `knowledge-v2`: manifest sha256 `4a2f61a303bfdd14ee99be13ea4403c2e3b3849410e5455a3f0fda4b3e75681e`, lock sha256 `20cf6b0b25c0d4cb103a02bb25cd9253f135487ffc5307f084b1aeceaf8a3ca5` |

The dataset, label, lock and knowledge hashes match `final-heldout-v1` exactly.

## Evidence

| Item | Location | SHA-256 |
|---|---|---|
| Run bundle: all 160 predictions, output packages and measurements, plus the run and score logs | release [`eval-104-v1`](https://github.com/hridaypradhan/claim-denial-triage-agent/releases/tag/eval-104-v1), asset `final-heldout-v1-escalate-all-bundle.zip` (331,172 bytes) | `e2f5691762474b4eb3d5bd5ef24463927eb5dd70f0d1f18afe3ff53b0b57528a` |
| Per-file checksums for the bundle | [`SHA256SUMS-files.txt`](SHA256SUMS-files.txt) | n/a |
| Experiment record | [`experiment.json`](experiment.json) | `ced61bbfc0b275353b4e2ad46ecaf03ca528bf359bf2a05355f0b769dfcf9909` |
| Scores | [`results.json`](results.json) | `d3f5f653bbea65b92a436999da348645fa3167a06dd2f85011a51a7aed7564a8` |
| Failure records | none: 160/160 runs completed | n/a |

## Reproducing

This needs no API key and makes no model calls:

```
python -m evaluation.final_experiment run   --plan evaluation/final_heldout_escalate_all_plan.json --code-commit f7fd3795b6876add2b0e3a09e935242da0aee893
python -m evaluation.final_experiment score --plan evaluation/final_heldout_escalate_all_plan.json
```
