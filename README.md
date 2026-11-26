# Q5–Q7: Timestamp correction with two LLMs

**Code:** `app/q5_fix.py` (logic) · `app/q5_tab.py` (GUI tab "Fix timestamps") · `app/run_q5_all.py` (terminal runner)
**Version used for the official runs:** `Q5 final · prompt v4 + self-check · v6 (GPT-OSS + Qwen)`, run on 14 Nov 2026

## What Q5 does
The LLM gets the raw cases of the insurance-claims log and must **find and fix the wrong timestamps by itself**.
It is **not** told which events are wrong. The answer is scored against the 29 wrong events found in Q1
(E1 missing ×5, E2 malformed ×5, E3 negative duration ×5, E4 out of order: 7 swapped pairs = 14 events).

| | |
|---|---|
| **LLM 1** | `openai/gpt-oss-120b`: GPT-OSS 120B (OpenAI), via Groq |
| **LLM 2** | `qwen/qwen3.8-27b`: Qwen 3.8 27B (Alibaba), via Groq |
| **Method A: statistical** | median duration of each step, plus the typical (P5–P95) and observed (min–max) range, learned from the 78 internally consistent cases |
| **Method B: machine learning** | Random Forest regressor (300 trees, out-of-fold) that predicts each step's duration from activity, user, previous user, cost, hour and weekday |
| **Self-check** | A rule-based checker (valid value, correct order, same day, step length in the observed range, known hour kept) sends cases that break a rule back to the same LLM, for at most 2 rounds (Self-Refine idea, Madaan et al. 2023). The Q1 answer key is never used here. |

Llama 3.3 70B was planned as LLM 2, but Groq retired it from the free tier on 16 Aug 2026, so Qwen 3.8 27B was used instead.

## The 4 timestamp error types (from Q1)
| Type | What is wrong | Example in the log | How it must be fixed |
|---|---|---|---|
| **E1: missing** (5 events) | the timestamp is empty | Case_28 · Verify Documents · *(empty)* | put a time between the step before and the step after, using a typical step duration |
| **E2: malformed** (5 events) | only the date and hour, no minutes or seconds | Case_13 · Evaluate Claim · `2026-09-13T16` | keep the known hour (16:00–16:59) and choose minutes that fit the neighbouring steps |
| **E3: negative duration** (5 events) | Approve is about 15 min **before** Evaluate | Case_5 · Approve 13:55, but Evaluate 14:10 | move Approve to after Evaluate and before Close |
| **E4: out of order** (7 pairs = 14 events) | the Evaluate and Approve timestamps are **swapped** | Case_4 · Evaluate 14:22, Approve 12:27 | swap them back (Evaluate 12:27, Approve 14:22) |

Normal order of every case: Register Claim → Verify Documents → Evaluate Claim → Approve Claim → Close Claim. Each step normally takes 30–120 minutes.

### How each fix is scored
- **TP**: a wrong event that was changed. **FN**: a wrong event that was missed. **FP**: a correct event that was changed (should not happen). **TN**: a correct event left alone.
- **Correct repair**: the new value is a valid timestamp, it keeps the known hour (E2), and the whole case is back in the correct order on the same day.
- **Hallucination**: an invented event, an invalid value, or a correct event that was changed.

## How to run
```
cd app
python -m streamlit run app.py     # tab "Fix timestamps": choose LLM + method, click "Run correction"
```
Needs a Groq API key in `app/.streamlit/secrets.toml` (`GROQ_API_KEY = "..."`). Demo mode works without a key.

## Q6: results (final, after the self-check)
Rows: method · columns: LLM · ground truth: the 29 wrong events of Q1 (500 events in total).

**Accuracy**

| | GPT-OSS 120B | Qwen 3.8 27B |
|---|---|---|
| A: Statistical | 1.00 | 1.00 |
| B: Machine learning | 1.00 | 1.00 |

**Precision**

| | GPT-OSS 120B | Qwen 3.8 27B |
|---|---|---|
| A: Statistical | 1.00 | 1.00 |
| B: Machine learning | 1.00 | 1.00 |

**Recall**

| | GPT-OSS 120B | Qwen 3.8 27B |
|---|---|---|
| A: Statistical | 1.00 | 1.00 |
| B: Machine learning | 1.00 | 1.00 |

**F1**

| | GPT-OSS 120B | Qwen 3.8 27B |
|---|---|---|
| A: Statistical | 1.00 | 1.00 |
| B: Machine learning | 1.00 | 1.00 |

**Correct repair rate** (the fixed timestamp is valid and puts the case back in the correct order)

| | GPT-OSS 120B | Qwen 3.8 27B |
|---|---|---|
| A: Statistical | 1.00 | 1.00 |
| B: Machine learning | 1.00 | 1.00 |

**Hallucination rate** (invented events + invalid values + correct events that were changed, over all outputs)

| | GPT-OSS 120B | Qwen 3.8 27B |
|---|---|---|
| A: Statistical | 0.00 | 0.00 |
| B: Machine learning | 0.00 | 0.00 |

All 4 combinations: TP 29 · FP 0 · FN 0 · TN 471 · invented events 0 · invalid values 0.

**First pass (the LLM's first answer, before the self-check)** is in `q6_metrics.csv` (rows with `stage = first pass`).
Note: accuracy is high partly because 471 of the 500 events were already correct, so precision, recall, F1 and repair rate are the more informative metrics.

## Q7: time and tokens
Per-call seconds and input/output tokens for every run are in `llm_usage.csv`. The app also shows them at the bottom of the "Fix timestamps" tab and in the "Usage & cost" tab.

## ⚠️ Red or yellow messages during a run: please DON'T change the code
These messages come from **Groq's free tier**, not from a bug. The code handles them automatically.
**The only thing that matters is the error analysis under the results:** if it shows
**29 fixed correctly · 0 missed · 0 bad repair · 0 changed a correct event**, the run is complete and valid.

| Message you may see | What it means | What the code does |
|---|---|---|
| `1 of N calls failed: empty answer from the model (no JSON)` | Groq sometimes returns an empty reply | asks again with smaller batches; the self-check catches anything left |
| `Error code: 429 - Request too large ... output tokens per minute (OTPM)` | Qwen's free tier allows only 1,000 output tokens per minute | that batch is skipped, then the self-check fixes those cases |
| `Error code: 429 - Rate limit reached ... tokens per minute (TPM)` | too many tokens in one minute | waits exactly as long as Groq says, then continues |
| `Failed to validate JSON` | the model's JSON had a small format error | asks again without strict JSON mode |
| `Groq's DAILY limit for this model is used up` | 200k tokens/day per model on the free tier | the run stops; **try again the next day**. Results of a stopped run are not valid. |
| `The Groq API key was refused (401)` | wrong key in `secrets.toml` | fix the key |
| `... is not available for this API key` | Groq has retired that model | choose the other model, and don't add Llama back |

What happened in the official runs (14 Nov 2026): GPT-OSS A had 1 empty answer (1 of 14 calls), and Qwen B had 1 "request too large" (1 of 12 calls).
Both were recovered, and **all 4 runs still fixed 29/29 errors**.

Other things that are **normal**:
- **First pass below 100%:** the first answer is a blind guess; the self-check rounds fix the rest. This is the point of the self-check, not a bug.
- **Slightly different numbers on a re-run:** LLMs are not fully deterministic.
- **The Q6 tables say "not run yet":** the tables only remember runs since the page was opened. Refreshing the page clears them.
- **In the fixed log, a swapped pair keeps its original row position:** the timestamps are correct, and process-mining tools sort by time.

**Please don't edit `q5_fix.py` or `q5_tab.py`:** the reported results were produced with exactly this version (v6).

## Files in this folder
| File | Content |
|---|---|
| `q6_metrics.csv` | all metrics, per method × LLM × stage (final / first pass) |
| `llm_usage.csv` | time and tokens of every LLM call (Q7) |
