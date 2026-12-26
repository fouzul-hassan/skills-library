# PitCrew: a general workflow for ML research

Version 2.0.0 (general) · 27 Dec 2026

PitCrew pairs each phase of a research project with the checks that must pass and the MCP servers and skills that do the work. It follows Karpathy's "A Recipe for Training Neural Networks" (2019): inspect data → skeleton and dumb baselines → overfit → regularise → tune.

**How to use it**

1. Copy this file into the project repo.
2. Fill in the project card (section 1). Everything project-specific goes there; leave the rest unchanged.
3. Work through the stops in order. Do not pass a stop until its exit condition is met.
4. Copy the phase checklist (section 5) into `STATE.md` at the start of each stop.

Replace every `<...>` placeholder. ◇ marks a community server (see rule 10).

---

## 1. Project card

| Field | Value |
|---|---|
| Project | `<name>` |
| Research question | `<one sentence, answerable yes/no or with a number>` |
| Main claim, if it works | `<one sentence>` |
| Closest prior work | `<paper>`; we differ by `<one difference>` |
| Target venue and deadline | `<venue>`, `<date>`, `<page limit>` |
| Datasets | `<name, licence, access status, N subjects/samples>` |
| Unit of generalisation | `<subject / session / site / document / image>` |
| Primary metric | `<one metric>` |
| Chance level or trivial baseline | `<value and how it was computed>` |
| Base paper to reproduce | `<paper, repo, licence, reported number>` |
| Controls | `<inputs that should bring performance to chance>` |
| Seeds and folds | `<n seeds × n folds>` |
| Compute and budget | `<Colab / cluster / HF Jobs, GPU, max hours>` |
| Go/no-go threshold | `<number>` by `<date>` |
| If no-go | `<pivot / negative-result paper / stop>` |
| Ethics and data agreements | `<approval ID / not needed, and why>` |
| Repo · data path · runs path | `<url>` · `<path>` · `<path>` |

---

## 2. Operating rules

1. **Separate editing from running.** Experiments run on the remote compute in the project card. The local PC edits code and reads results.
2. **Logic in `.py`, not notebooks.** One entry point per phase, e.g. `recipe/run_<phase>.py`. A notebook only mounts storage, pulls the repo and calls the runner. Clear outputs before committing.
3. **Predict before you run.** Write the expected result next to each step. Investigate any mismatch, including results that are better than expected.
4. **One change at a time.** Each ablation changes one thing against fixed seeds and fixed splits.
5. **Split by the unit of generalisation.** Split before windowing, normalising, augmenting or selecting features. Fit every statistic on the training split only.
6. **The test set is touched once.** Tune on validation. Log every test evaluation in `STATE.md`.
7. **Equal effort for baselines.** Give baselines the same tuning budget, preprocessing and splits as your model.
8. **Every number is traceable.** Each number in the paper maps to a commit, config, seed and run folder.
9. **Privacy.** Literature searches use generic terms, not the unpublished idea. The user enters tokens; they are never pasted into chat. Data and checkpoints stay out of git. Participant data goes only where its agreement allows.
10. **Vet community servers (◇).** Before installing, check the repository, licence and last update, and use a least-privilege token.

---

## 3. The workflow

| # | Stop | What happens | Exit condition | Tools |
|---|---|---|---|---|
| 0 | **Question + novelty** | State the claim, find the closest work, set the kill criterion | Project card complete; the difference from the 3–5 closest papers fits in one sentence | alphaXiv · Consensus · Semantic Scholar ◇ · PubMed / bioRxiv (biomedical) |
| 1 | **Setup** | Repo, environment, compute, storage, data access, licences | A clean clone runs a smoke test on the remote machine | GitHub MCP · Colab MCP · `huggingface-skills:hf-cli` |
| 2 | **Become one with the data** | Look at raw samples, labels, distributions, duplicates, artefacts and leakage | Data note written; splits frozen and committed | Colab MCP · `dataviz` · `huggingface-skills:huggingface-datasets` |
| 3 | **Skeleton + dumb baselines** | Full train/eval loop with a trivial and a linear model; loss at init; overfit one batch; controls | Sanity tests pass; controls sit at chance | `engineering:testing-strategy` · `engineering:debug` · TensorBoard · Context7 |
| 4 | **Go/no-go gate** | Cheapest experiment that could kill the idea | Decision recorded against the threshold set at stop 0 | Colab MCP · `dataviz` · alphaXiv |
| 5 | **Reproduce the base paper** | Run the published method on your pipeline | Within the tolerance you set beforehand, or the gap is explained | Colab MCP · TensorBoard · `engineering:code-review` |
| 6 | **Build the model** | Add one component at a time: overfit, then regularise, then tune | Beats the reproduced baseline on validation across seeds | Context7 · Hugging Face MCP · `engineering:architecture` |
| 7 | **Optimise compute** | Mixed precision, data loading, profiling, memory fit | Full matrix fits the budget; metrics match the unoptimised run | `nvidia-skills:nvidia-skill-finder` · `huggingface-skills:hf-mem` |
| 8 | **Experiment matrix** | Seeds × folds × ablations × controls × baselines | Every planned cell is filled or marked failed with a reason | Colab MCP · TensorBoard or Trackio · scheduled checks |
| 9 | **Evaluate + figures** | Test-set run, statistics, error analysis, robustness | Every claim has a figure or table and an uncertainty estimate | `dataviz` · `xlsx` skill |
| 10 | **Related work + citations** | Search again for new papers; verify every reference | Every citation resolves and supports its sentence | alphaXiv · Semantic Scholar ◇ · Consensus · PubMed |
| 11 | **Write** | Figures first, then results, method, introduction, abstract | Claims match the evidence; within page limit | `pdf` skill · `dataviz` · Overleaf ◇ (optional) |
| 12 | **Review + release** | Mock reviews, anonymised code, artefacts, submission | Major objections answered; a clean clone reproduces the main table | Reviewer agents · `engineering:code-review` · GitHub MCP |

**Order matters in two places.** Stop 0 checks novelty before any code is written; stop 10 only catches what appeared since. Stop 4 comes before the expensive work, so a weak idea fails cheaply.

### Stop 2: data checks

- [ ] Viewed at least 50 raw samples, including the extremes
- [ ] Class balance, missing values, duplicates and near-duplicates counted
- [ ] No unit of generalisation appears in more than one split
- [ ] No shortcut predicts the label: recording order, session, site, file length, trial timing
- [ ] Units, scale, sampling rate and label alignment confirmed against the dataset paper

### Stop 3: sanity tests

- [ ] Loss at initialisation matches theory (e.g. `ln(C)` for balanced `C`-class cross-entropy)
- [ ] One batch can be overfitted to near-zero loss
- [ ] Changing one sample does not change another sample's output (batch-mixing test, in eval mode)
- [ ] Shuffled labels give chance on held-out data
- [ ] An input-independent baseline (zeroed input) does worse than the real input
- [ ] The metric code gives the right answer on a hand-computed example

### Stop 4: decision record

```text
Question:          Can <signal/method> do better than <baseline> at all?
Threshold:         <set at stop 0; do not edit after seeing results>
Result:            <mean ± uncertainty, n>
Decision:          GO / PIVOT / STOP
Reason:            <one sentence>
```

### Stop 9: statistics

- Report the mean, a measure of spread and `n`, and say what `n` counts. Seeds are not subjects.
- Use paired comparisons when methods share the same folds or subjects.
- Aggregate to the independent unit before testing. Windows from one recording are not independent samples.
- Correct for multiple comparisons when testing several datasets, metrics or variants.
- Give effect sizes and confidence intervals, not only p-values.
- Show per-subject or per-class results, including where the method fails.

---

## 4. Controls by research type

Choose at least two and add them to the project card. If a control scores above chance, stop and find the leak.

| Research type | Useful controls |
|---|---|
| Brain or biosignal decoding | Time-shifted signal · zeroed or noise input · shuffled signal–label pairs · held-out subjects |
| Multimodal | Each modality alone · mismatched pairs |
| Generation from a signal | Noise input to the same generator · evaluation without teacher forcing · retrieval against distractors |
| Vision or medical imaging | Background only · held-out site or scanner · patient-level split |
| Text or LLM | Prompt-only or label-prior baseline · contamination check · paraphrased test set |
| Self-supervised learning | Random-init frozen encoder · supervised from scratch · collapse check (embedding variance or rank) |
| Audio or speech | Unprocessed mixture · held-out speakers · oracle upper bound |
| Time series | Last-value or seasonal-naive forecast · strictly chronological split |

---

## 5. Phase checklist (copy into each phase)

```markdown
### Stop <n>: <name> (started <date>)
- [ ] Expected result written before running
- [ ] Fixed seed, fixed splits, one change vs the previous run
- [ ] Controls run and at chance
- [ ] Results and figures saved under runs/; key numbers logged in STATE.md
- [ ] Code committed and pushed with notebook outputs cleared
- [ ] Exit condition met: <evidence>
```

### `STATE.md` run log

```markdown
| Date | Run ID | Commit | Config | Seed | Change vs previous | Expected | Got | Split | Next |
|---|---|---|---|---|---|---|---|---|---|
```

---

## 6. Suggested repo layout

```text
<project>/
├── PitCrew.md          # this file, with the project card filled in
├── STATE.md            # current stop, run log, decisions
├── configs/            # one config per experiment
├── splits/             # frozen split files (IDs only, no data)
├── src/                # model, data and metric code
├── recipe/             # one runner per phase
├── tests/              # sanity tests from stop 3
├── notebooks/          # thin launchers only
├── paper/              # LaTeX and figure scripts
└── .gitignore          # data, checkpoints, runs, .env
```

---

## 7. Servers

Set up only what the current stop needs. Project config goes in `.mcp.json` at the repo root; servers load in the next Claude Code session, after you approve them.

| Server | Publisher | Auth | Config |
|---|---|---|---|
| Colab MCP | Google | Google sign-in; open a Colab notebook first | `uvx git+https://github.com/googlecolab/colab-mcp` |
| Context7 | Upstash | None (optional API key for higher limits) | `https://mcp.context7.com/mcp` |
| GitHub MCP | GitHub | Fine-grained token in `GITHUB_PAT`, limited to this repo | `https://api.githubcopilot.com/mcp/` |
| Semantic Scholar ◇ | Community | Optional free API key | `uvx s2-mcp-server` |
| Hugging Face | Hugging Face | claude.ai connector | n/a |
| alphaXiv, Consensus, PubMed, bioRxiv | claude.ai connectors | claude.ai sign-in | n/a |

**Optional**

| Tool | Add it when |
|---|---|
| Weights & Biases or Trackio | Several people need to see the same runs; otherwise TensorBoard is enough |
| Zotero MCP ◇ | You keep a Zotero library |
| Overleaf MCP ◇ | You have Overleaf Git access (a paid feature) |

---

## 8. Shortcuts by project type

| Project | Stops to run |
|---|---|
| Full method paper | All |
| Benchmark or challenge entry | 0–4, 6–9; read the submission rules at stop 0 |
| Reproducibility or negative result | 0–3, 5, 8–12 |
| Workshop or short paper | All, with a smaller matrix at stop 8 |
| Dataset paper | 0–3, 8–12, plus ethics, licence and a datasheet |
| Survey | 0, 10–12, plus a written search protocol and inclusion criteria |
| Student project | All; supervisor signs off at stops 0, 4 and 9 |

---

## 9. Starter prompt for a new project

```text
Read PitCrew.md and STATE.md. We are at stop <n>.
Before writing code: state the exit condition, the expected result,
and the one thing that changes from the previous run.
Do not run experiments locally. Do not touch the test split.
If a control is above chance or a result differs from the prediction,
stop and investigate before continuing.
```
