# PitCrew: tools at every stop of an ML implementation

Version 1.0.0 · 27 Dec 2026 · first used for ATTUNE (EEG-guided selective listening, Interspeech 2027)

PitCrew pairs each phase of an implementation with the MCP servers and skills that do the work. Experiments run remotely (Colab); this PC only edits code and reads results. It follows Karpathy's "A Recipe for Training Neural Networks" (2019): inspect data → skeleton and dumb baselines → overfit → regularise → tune.

## Operating rules
1. **Never run experiments locally.** Code lives in the fork on Drive (`MyDrive/22. Research/1.COCKTAIL-PARTY/attune-eeg`). The notebook only mounts Drive, runs `git pull` and calls one runner `.py`.
2. **Logic in `.py`, not notebooks.** One entry point per phase (for example `recipe/run_recipe.py`). Clear notebook outputs before committing.
3. **Predict before you run.** Write the expected result next to each step; investigate any mismatch before moving on.
4. **One change at a time.** Each ablation changes one thing against a fixed seed and fixed splits.
5. **Privacy.** Literature searches use generic research terms only. Tokens are entered by the user, never pasted into chat. Data and checkpoints stay out of git.
6. **Always log to TensorBoard.** Every script and training run writes scalars, figures and text to `<out>/tb` under `runs/`, even when nobody reads them live. Open with `%tensorboard --logdir runs` in Colab. Recipe scripts use `recipe/tblog.py`; TRUST-TSE trainers log to `runs/trust_tse/<dataset>/`.
7. **Community servers** (marked ◇) are checked before installing: repository, licence, last update, and least-privilege tokens.

## The workflow

| # | Stop (milestone) | What happens | Tools | Status |
|---|---|---|---|---|
| 0 | **Setup** (M0) | Fork, Colab runtime, Drive data, environment | **Colab MCP** (run cells, read outputs) · **GitHub MCP** (issues per milestone) · `huggingface-skills:hf-cli` (UBM, w2v-BERT, SepFormer weights) | Colab, GitHub: configured · HF: connected |
| 1 | **Become one with the data** (Karpathy 1; D1–D6) | Inspect KUL, DTU and Jehn: leakage, scale, envelope tracking | **Colab MCP** · `dataviz` skill · `huggingface-skills:huggingface-datasets` | Done for KUL ✓ |
| 2 | **Skeleton + dumb baselines** (Karpathy 2) | Linear decoder, controls, loss@init, overfit one batch, batch-mixing test | `engineering:testing-strategy` · `engineering:debug` · **TensorBoard** · **Context7** (current PyTorch, SciPy, MNE docs) | Done for KUL fold 1 ✓ |
| 3 | **Go/no-go gate** (Gates A, C) | Accuracy by confidence bin; risk-control simulation at n = 10/17/28 | **Colab MCP** · `dataviz` · **alphaXiv** (conformal risk control, Learn-then-Test) | Next |
| 4 | **Reproduce the base paper** (M1) | TRUST-TSE stage 1 on the L4, compare with published numbers | **TensorBoard** (`%tensorboard --logdir runs`) · **Colab MCP** · `engineering:code-review` | |
| 5 | **Build our model** (M2–M5) | UBM encoder + LoRA, coupling head, act/pass-through policy | **Context7** (universal-brain, PEFT, SpeechBrain, Hydra) · **Hugging Face MCP** (model cards, licences) · `engineering:architecture` (decision records) · `simplify` | |
| 6 | **Optimise for the GPU** | Mixed precision, data-loading throughput, profiling, memory fit | **NVIDIA skills** via `nvidia-skills:nvidia-skill-finder` (each needs approval) · `huggingface-skills:hf-mem` | |
| 7 | **Run the experiment matrix** (M6–M7) | Seeds × folds × listener hold-out × controls | **Colab MCP** · **TensorBoard** · `loop` / `schedule` (check long runs) · **Trackio** (optional, HF) | |
| 8 | **Evaluate + figures** (M8) | Risk-coverage curves, STOI/harm tables, typical-hearing → hearing-aid transfer | `dataviz` · `xlsx` skill · TensorBoard logs read through Colab MCP | |
| 9 | **Related work + citation check** | New 2027 papers, verify every reference | **alphaXiv** · **Semantic Scholar MCP** ◇ (citation graph) · **Consensus** · **PubMed** · **OpenAlex** (needs authorisation in claude.ai) | S2: configured |
| 10 | **Write the paper** (M9) | 4-page Interspeech paper, figures, PDF | `pdf` skill · `dataviz` · **Overleaf MCP** ◇ (optional) | Overleaf: not set up (needs Overleaf Git, a paid feature) |
| 11 | **Review + release** | Mock reviews (supervisor and Area Chair agents), anonymised code release, page for co-authors | Reviewer agents · `engineering:code-review` · **claude-artifacts** · **GitHub MCP** | |

## Servers and where they come from

| Server | Publisher | Transport | Auth | Config |
|---|---|---|---|---|
| Colab MCP | Google (official, `googlecolab/colab-mcp`) | local, `uvx` | Google sign-in in the browser; open a Colab notebook first | `uvx git+https://github.com/googlecolab/colab-mcp` |
| Context7 | Upstash | hosted HTTP | none (optional API key for higher limits) | `https://mcp.context7.com/mcp` |
| GitHub MCP | GitHub (official) | hosted HTTP | fine-grained token in env var `GITHUB_PAT` (repo: read/write on `attune-eeg` only) | `https://api.githubcopilot.com/mcp/` |
| Semantic Scholar ◇ | community (`s2-mcp-server`) | local, `uvx` | optional free S2 API key | `uvx s2-mcp-server` |
| Hugging Face | Hugging Face (claude.ai connector) | hosted | already signed in | — |
| alphaXiv, Consensus, PubMed, bioRxiv | claude.ai connectors | hosted | already connected | — |

**Not used:**
- **Weights & Biases MCP:** not needed; TensorBoard is enough.
- **TensorBoard MCP** ◇ (`tb-query`): logs live on Colab/Drive, not this PC, so Claude reads them through Colab MCP instead.
- **Zotero MCP** ◇: Zotero is not installed. Add it if you start a Zotero library.
- **Jupyter MCP:** replaced by Colab MCP.
- **arXiv MCP:** alphaXiv covers arXiv.

Project config lives in `c:\Workspace\Interspeech-Auditory-Research\.mcp.json`; servers load in the next Claude Code session (approve them when prompted).

## Phase checklist (copy into each phase)
- [ ] Expected result written before running
- [ ] Fixed seed, fixed splits, one change vs the previous run
- [ ] Controls run (shifted EEG, zero EEG, audio-only) and at chance
- [ ] TensorBoard logs written (scalars + figures + text summary) under `runs/`
- [ ] Results and figures saved under `runs/` on Drive; key numbers logged in `STATE.md`
- [ ] Code committed and pushed with notebook outputs cleared

## Reference implementation
- Repo: `attune-eeg` (fork of TRUST-TSE, Apache-2.0)
- Phase 1–2 runner: `recipe/run_recipe.py`; notebook: `notebooks/run_colab.ipynb`
- Plan: `research/selective-listening-is2027/03_method/Implementation_Plan.md`
