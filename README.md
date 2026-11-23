# project-veritas

A statistics auditor for published research papers. Give it a paper and the raw
data behind it: it extracts every published statistic, recomputes each one from
the data, and shows the exact calculation behind every match or mismatch.

Built and validated on a real case: it audited my MD thesis on REM vs. NREM sleep
apnea and flagged both known value errors in it (errors independently confirmed by
a separate hand analysis of the raw data).

**AI disclosure:** Built with AI assistance for code drafting. Every feature,
threshold, and test protocol was chosen by me, and the validation case (my own
thesis, with independently known errors) was my design. AI accelerated the work;
it did not make the scientific decisions.

## Why

Published statistics are rarely re-checked. A transposed digit, an SD copied into
the wrong cell, a mean that is not the mean of the cohort: errors like these
survive into the literature because verification is tedious. project-veritas makes
it mechanical. The auditor never takes the paper's word; it recomputes from raw
data and shows the exact expression that produced each verdict.

## How it works

There is one pipeline. No embeddings, no vector store, no chat interface. A single
OpenAI-compatible endpoint for extraction is the entire model dependency.

```
paper (txt/docx) ──┐
                   ├──► extract (LLM) ──► gauntlet ──► verify (battery) ──► report
raw data (csv/xlsx)┘         │               │              │
                    every statistic     discarded with  each statistic recomputed
                    with its snippet    a reason        from the data (pandas):
                                                        verdict + provenance
```

1. **Extract.** An LLM (whatever your endpoint serves; configured in
   `config.yaml`) reads the paper in chunks and proposes every statistic: value,
   kind (mean/std/count/p/r/other), table, and the exact snippet containing it. A
   deterministic gauntlet then checks each proposal: the snippet must really occur
   in the paper, the value's digits must appear in that snippet, kinds must come
   from a fixed vocabulary, and duplicates across overlapping chunks are merged.
   The LLM proposes; it never verifies. Anything that fails a check is discarded
   with the reason recorded, never silently dropped.
2. **Verify.** No LLM in this step. A battery recomputes what the data can
   produce: every mean, SD, min, max, median, and count, overall and per
   subgroup, which comes to 2,773 candidate statistics for the 42-patient cohort.
   Each published statistic is compared against the battery at a strict ±0.01
   absolute tolerance (justified by a tolerance sweep, below), with semantic
   de-duplication so each match stays unique.
3. **Verdicts with provenance.** Every result carries the exact pandas expression
   that produced the number:

   > MATCH: Total Sleep Time (Male) = 362.04 →
   > `df.loc[df['sex']==1, 'tst_min'].mean()` = 362.0437

   A published value that ties between an overall statistic and one or more
   subgroup statistics resolves to the overall one and is labelled
   `MATCH (tie-break: overall)`, so the inference is visible in the report instead
   of folded into a plain MATCH. Remaining ties go to the user as a dropdown
   listing every candidate. Nothing is silently guessed.

## The validation case

I validated the tool against my own thesis, whose errors are independently known
from a prior hand analysis:

| Known error | Published | True value | Tool verdict |
|---|---|---|---|
| REM-AHI total mean | 59.92 | 54.92 | NO MATCH (all 3 occurrences) |
| REM-AHI female SD | 31.04 | 41.04 | NO MATCH |

2/2 known errors detected, zero false verifications, at every tolerance tested
(±0.001 to ±0.05). A third, test-selection error (a one-sample t-test presented
in a REM-vs-NREM context) is documented but out of scope: value verification
checks numbers, not test choices.

The tolerance was chosen empirically. A sweep from ±0.001 to ±0.05 puts the
coverage peak at ±0.01, with zero false matches of the known errors at any
tolerance. Wider tolerances lose matches rather than gain them: more published
values fall inside the window, so more of them become ties and are withheld as
collisions instead of being credited.

![tolerance sweep](docs/validation_tolerance_sweep.png)

## The subgroup-SD correction, and which numbers predate it

This needs saying before any of the tables, because it decides which of them you
can compare to each other.

An earlier version of the battery had a dead guard that was always false, so
subgroup **means** and **counts** were built but subgroup **standard deviations
were never computed at all**. In that state the auditor compared published
subgroup SDs against a battery that could not contain them and reported them as
NO MATCH. On the 233-statistic gemma artifact that was 43 standard deviations
scored against data that did contain the values. It was a false-mismatch
generator, and it is the reason the first published match counts came out low.

After the fix, on that same artifact, the same 43 SDs drop to 5 NO MATCH and
overall MATCH rises from 59 to 77 (NO MATCH 56 to 18). Both known thesis errors
stayed flagged at every tolerance. Recall recovered; nothing was unmasked.

Now the part that matters for reading the model table: the figures of **80
verified for gemma-4-31b and 70 for ling-3.0-flash** were produced under that
broken battery. Neither model's extraction caused them. Both extracted subgroup
SDs correctly and every one passed the gauntlet (61 and 57 SD entries
respectively), so the models were supplying values the battery had no place to
put. Those two numbers are historical and understate what the current code finds.
On the fixed battery the same two committed artifacts give 109 and 100.

## Run summary

Two extractions are committed. Both are audited by the current code.

**`cx/gpt-6-luna`, full paper, 36 of 36 chunks, no truncated chunk, 18 minutes**,
in `runs/extracted/extracted_luna_full.json` and `runs/audits/audit_luna_full.json`.
This is the primary run and the one to quote:

| Verdict | n | Meaning |
|---|---|---|
| MATCH | 124 | Recomputed from data, expression shown |
| MATCH (tie-break: overall) | 11 | Tied with a subgroup coincidence; overall statistic won |
| MATCH (restatement) | 78 | The paper restates a verified number in prose |
| NO MATCH | 52 | No data-supported value (includes the 2 known errors) |
| COLLISION | 39 | Genuine ties, resolved by the user via dropdown |
| UNCHECKABLE | 182 | p-values, correlations, percentages, outside the battery's scope |

486 statistics extracted, all 486 validated, none discarded. 213 verified against
the data. Both known errors flagged.

**`gemma-4-31b`, full paper, 4.3 minutes, no coverage gaps**, 233 statistics, in
`runs/extracted/extracted_gemma31_full.json`. This is the artifact
`validate_case.py` audits, because it is small enough to re-run quickly:

| Verdict | n | Meaning |
|---|---|---|
| MATCH | 77 | Recomputed from data, expression shown |
| MATCH (tie-break: overall) | 7 | Tied with a subgroup coincidence; overall statistic won |
| MATCH (restatement) | 25 | The paper restates a verified number in prose |
| NO MATCH | 18 | No data-supported value (includes the 2 known errors) |
| COLLISION | 18 | Genuine ties, resolved by the user via dropdown |
| UNCHECKABLE | 88 | p-values, r coefficients, outside the battery's scope |

Those 233 figures are post-fix, and the committed `runs/audits/audit_gemma31_full.json`
is the current battery replayed against the committed extraction, so the file and
this table agree. The pre-fix counts were 59 MATCH and 56 NO MATCH; if you see
those numbers anywhere, the artifact predates the SD fix.

Full methodology and per-run reports: [`docs/`](docs/).

## Model choice

Two extraction models were compared on an identical protocol, then both were run
over the full paper.

**10-chunk A/B** (chunks 0 to 9, identical pipeline and audit). These audits
predate both the restatement classification and the subgroup-SD fix, so their
verdict columns are not comparable to the tables above:

| Model | Time (s) | Stats | MATCH | NO MATCH | COLLISION | UNCHECKABLE |
|---|---|---|---|---|---|---|
| gemma4:31b | 23 | 23 | 6 | 10 | 3 | 4 |
| ling-3.0-flash | 63 | 31 | 6 | 14 | 3 | 8 |

gemma-4-31b was about three times faster than ling on this section and produced
the tighter extraction. ling's higher yield is partly over-extraction: roughly six
of its finds are AASM scoring definitions (apnea at 90% or more over 10 s,
hypopnea at 30% or more over 3 s), which are methodology constants rather than
cohort statistics. Both models put every proposed statistic through the gauntlet
with zero discard noise.

**Full-paper runs** (all 36 chunks), audited by the current code:

| Model | Extraction | Verified under the fixed battery |
|---|---|---|
| gemma-4-31b | 4.3 min, 233 stats, no gaps | 109 |
| ling-3.0-flash | 6.5 min, 234 stats | 100 |
| cx/gpt-6-luna | 18 min, 486 stats, no gaps | 213 |

Luna extracts roughly twice as many statistics as the other two, which is why 213
of its values verify against the data rather than about 100, and why it is the
default in `config.yaml` despite the cost in time.

Twelve numeric values appear identically in both the gemma and ling extractions,
covering the cohort core: the age bounds, the exclusion-criteria counts, and the
headline p-value. The verdicts are model-independent, because the verifier is
deterministic and the extractor only proposes.

## Features

Every published value the battery cannot assign to exactly one statistic becomes
a dropdown of the actual candidates, in the same interface that runs the audit.
Known-safe skips are operator decisions.

Extraction checkpoints per chunk. A manifest records completed chunks and their
entries, so an interrupted run resumes where it stopped rather than paying for
the whole paper again. Chunk keys include a hash of the chunk text, so editing
the paper invalidates stale progress instead of reusing it. Transient upstream
failures retry with backoff, and a genuine authentication error fails immediately
rather than burning a minute of retries.

A truncated chunk is flagged in the output as `extraction_incomplete`. Unparseable
model output is reported, never guessed. Any OpenAI-compatible provider works
(local LM Studio, Ollama, hosted routers); keys live in `~/.veritas/`, never in
the repo.

## Quick start

```bash
git clone https://github.com/Mahyarrk/project-veritas
cd project-veritas
uv sync
uv run streamlit run gui.py
```

Set the base URL, API key and model on the first screen. That is the only endpoint
the tool asks for. There is no embedding model to configure, because nothing in
the pipeline embeds anything. Then upload a paper and its dataset and press Run.

To reach the interface from another machine on your LAN, bind it explicitly:

```bash
uv run streamlit run gui.py --server.address 0.0.0.0 --server.port 8501
```

Streamlit serves no authentication. Keep that on a trusted network only.

The validation case needs the thesis dataset, which is not in the repo (see
limitation 5):

```bash
uv run validate_case.py           # audit the committed extraction artifact
uv run validate_case.py --fresh   # re-extract first (needs the endpoint + key)
```

Configure the extraction model and the audit tolerance in `config.yaml`. Supply
the key as `VERITAS_EXTRACT_KEY`; `VERITAS_EXTRACT_URL` and
`VERITAS_EXTRACT_MODEL` override the config block at run time.

## Limitations

1. **One validation case.** The tool was built and tuned on a single paper, my
   own thesis. It has not run blind on third-party papers yet; that is the next
   step.
2. **Value errors only.** The auditor checks whether published numbers match the
   data. It cannot detect wrong test choices, wrong denominators beyond the
   data's cohorts, or selective reporting.
3. **Recall is unmeasured.** Every MATCH shows the expression that produced it,
   but there is no gold-standard set of every statistic in the thesis, so how much
   of each paper actually gets checked is unknown. In the luna run, 182 of 486
   extracted values are uncheckable by construction. Coverage is a lower bound,
   not a measurement.
4. **The data must be the included cohort.** If the paper excluded participants,
   the file must contain only the included cases. Auditing unfiltered data
   produces false mismatches; I saw exactly that before fixing the input.
5. **The dataset is not published.** The thesis text is in the repo under CC BY
   4.0, but the patient-level CSV is not: 42 records, and age plus sex plus BMI
   uniquely identifies every one of them. A fresh clone can audit the committed
   extraction artifact, but `--fresh` needs data you supply.
6. **Statistical scope is bounded, and extraction is LLM-dependent.** p-values,
   correlation coefficients, and subset statistics beyond categorical splits (for
   example a BMI≥30 subgroup) are extracted but not yet recomputable; the battery
   covers means, SDs, min/max, medians and counts, overall and per categorical
   split. No extraction is exhaustive either. The gauntlet catches malformed
   proposals (one model emitted "20-65" as a single minimum; rejected) and a
   token-limited chunk is flagged rather than silently dropped, but a statistic
   the model never proposed is invisible to every later stage.
7. **The digit gate compares digit strings, not numbers.** The gauntlet strips
   every non-digit character before testing whether a value appears in its
   snippet, so a mistyped `5.992` passes against a snippet saying `59.92`, and two
   adjacent numbers can supply digits that no single number contains. The fix is
   to tokenise the numbers in the snippet and compare parsed decimals, which is a
   small change and the highest-value one left. Until then, read the gauntlet as
   catching invented values, not as catching re-punctuated ones.
8. **Collisions still occur in constant columns.** Boolean-like clinical columns
   whose values never vary produce statistics that tie each other endlessly. They
   are excluded from the numeric battery, but they can still be assigned as
   prevalences and then tie. Expect a handful of uninformative collisions on any
   dataset with near-constant flags.

## Author

**Dr. Mahyar Mirzazadeh, MD** - [LinkedIn](https://www.linkedin.com/in/mahyar-mirzazadeh-550b3b166)

## Repository layout

```
core.py           config, endpoint client, paper + dataset loading (one each)
extract.py        LLM statistic extraction, validation gauntlet, resume
verify.py         the auditor: battery, matching, tie-break, verdicts
gui.py            Streamlit UI, the only interface
validate_case.py  validation against known thesis errors + tolerance sweep
config.yaml       model settings, tolerance, paths
docs/             model benchmarks, validation protocols, technical reports
runs/extracted/   committed extraction artifacts, one per model
runs/audits/      audit reports, one per extraction
scripts/          utility scripts (validation chart generator)
sources/          thesis text (CC BY 4.0); the dataset is not committed
```

`verify.py` contains no model calls. That is the design, not an accident: the
extractor proposes claims, the auditor recomputes them from raw data and shows
the expression behind every verdict.
