# Codex optimization case study

Two PCs on the same account ran their usual workloads between **December 2 and 3, 2026**, with the reports ending at approximately **21:37 CET** on December 3. The baseline used GPT‑6 Astra High as its primary model. The optimized PC used GPT‑6.2 Sol as coordinator and GPT‑6.2 Astra, GPT‑6 Luna and GPT‑6.1 Terra for specialized work.

## Time and estimated credits

![Two bar charts comparing recorded usage time and estimated credits per hour. The optimized setup shows a shorter recorded usage window and a lower estimated credit rate.](figures/usage-and-credits.png)

| Measure | Baseline | Optimized | Change |
|---|---:|---:|---:|
| Recorded Codex usage time | 26 h 37 min | 20 h 36 min | −22.6% |
| Estimated credits per hour | 434.48 | 268.29 | −38.25% |
| Estimated total credits | 11,564.30 | 5,527.54 | −52.20% |
| Estimated credits per usage record, using rounded hourly figures | ≈4.99 | ≈0.67 | ≈−86.5% |

Recorded usage time measures the work intervals used in the reports. It does not isolate time spent on model inference or quantify time saved per completed task. The source summary reported a **−86.52%** change per record. The displayed records per hour are rounded, so dividing the displayed rates gives a slightly different result.

## Workload per hour

| Metric | Baseline | Optimized | Change |
|---|---:|---:|---:|
| Total logged tokens | 12.00 million | 82.64 million | ≈6.89× |
| Uncached input tokens | 334,162 | 1,101,550 | ≈3.30× |
| Output tokens | 74,930 | 141,188 | +88.43% |
| Reasoning tokens | 24,072 | 51,847 | ≈+115.4% |
| Usage records | 87 | 399 | ≈4.6× |

The report showed **+115.39%** for reasoning per hour. The displayed hourly values produce **+115.38%** after rounding. Cache accounted for **98.66%** of optimized input and **97.20%** of baseline input, an increase of **1.46 percentage points**. Total logged tokens were **1,702,640,944** and **319,341,262**, respectively.

Cached input is included in logged token volume. Reasoning can be part of reported output, so the two rows describe different views of the work. A usage record is a telemetry entry. The workloads were not matched by task, and the telemetry did not count successful completions.

## Optimized token distribution

![Stacked bar showing reported optimized token shares. GPT-6.2 Sol accounts for the largest share. The exact values are in the table.](figures/model-mix.png)

| Model or review category | Reported share |
|---|---:|
| GPT‑6.2 Sol | 88.17% |
| GPT‑6 Luna | 4.93% |
| GPT‑6.2 Astra | 1.88% |
| GPT‑6.1 Terra | 0.005% |
| Codex Auto-review | 5.01% |

The displayed shares sum to 99.995% because of rounding. Auto-review appears in the measured distribution and was excluded from the estimated credit calculation.

## Method and limits

- **Estimated credit equivalent.** The source comparison used the OpenAI credit rate card, assumed Standard speed on both PCs and excluded Auto-review. The rate card distinguishes uncached input, cached input and output. A model-level breakdown of those categories is needed to reproduce the totals independently. The figures describe an estimate for this measurement period. [OpenAI Standard credit rates](https://learn.chatgpt.com/docs/pricing#token-rates) · [OpenAI guidance on Auto-review and credits](https://help.openai.com/en/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans)
- **Quality.** The owner judged the optimized output *same or better* in ordinary use. This was a subjective observation without a blind review, common acceptance criteria or a matched set of tasks.
- **Weekly limits.** Token and credit estimates alone do not quantify subscription allowance savings. The effect on the weekly limit remains unmeasured. [OpenAI guidance on usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)
- **Source.** Aggregate usage figures come from the supplied two-PC report summaries. The charts use those figures. Private usage exports and conversation records are outside the repository.

## Outcome against the original goals

| Goal | Evidence from this comparison |
|---|---|
| Reduce consumption | Lower estimated credit equivalent per hour and per usage record in the observed period. |
| Maintain quality | Owner reported *same or better*. |
| Consult Astra automatically | The reference installation demonstrated automatic Astra consultation in an A2 pilot. [Revision review](../REVIEW.md) |
| Route work across models | The usage report records tokens across the listed models. Sol accounted for the largest share. |
| Improve cache utilization | Input cache share increased by 1.46 percentage points. |
| Extend the weekly allowance | Amount remains unmeasured. |
