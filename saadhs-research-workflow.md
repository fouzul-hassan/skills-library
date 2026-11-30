---
name: hassan-research-workflow
description: >-
  Hassan's research workflow for AI/ML/CV/NLP (and multidisciplinary medical/biosignal) papers aimed at
  A/A* conferences and Q1 journals. Given a topic, it scouts venues and live deadlines, runs a parallel
  multi-agent literature review with citation snowballing, builds a 7-column synthesis matrix and BibTeX,
  verifies every citation before it is used, finds ranked research gaps through four discovery channels
  (limitations, SOTA adaptation such as JEPA, cross-domain noise/denoising transfer, mechanism grounding),
  selects datasets and metrics, plans experiments for a single RTX 5090 (32 GB), and drafts short IEEE
  proposals or full papers. Derived from Saadh's research workflow (credit below).
metadata:
  author: Hassan
  version: "2.1.0"
  derived_from: "saadhs-research-workflow v1.3.0 by Saadh"
---

# Hassan's Research Workflow

> **Credits.** This workflow is derived from **Saadh's Research Workflow: Universal Literature Review & Zotero Pipeline** (v1.3.0) by **Saadh** (GitHub: SaadhJawwadh).
> Original: https://github.com/SaadhJawwadh/Skills-library/blob/main/saadhs-research-workflow.md
> The Consensus-first discovery protocol, the quality-filter doctrine, the 7-column synthesis matrix, the Gap A–E blueprints, the Zotero ingestion steps and the landscape-PDF export all come from Saadh's skill and are kept here with changes. Please check the upstream repository for its licence and terms before redistributing this file.
>
> **What Hassan's version adds:** venue and deadline scouting first; conference-aware filters; parallel agents; a mandatory citation-verification gate; four gap-discovery channels (including SOTA adaptation and cross-domain noise transfer); dataset, metric and RTX 5090 experiment planning; Claude Code and Windows adaptations; and short IEEE proposal writing.

---

## Run parameters
Set these at the start of every run. Ask the user only for the ones that are missing, and record the final values in `STATE.md`.

| Parameter | Default | Meaning |
|---|---|---|
| `topic` | required | Research topic or task |
| `year_from` / `year_to` | current year - 5 / current year | Publication window applied to **every** source (see recipes in Step 3) |
| `older_exception` | on | Allow seminal or benchmark papers older than `year_from`, looked up by title or DOI |
| `min_citations` | 5 | Use 0 or 1 for papers from the current year |
| `peer_reviewed_only` | off | When on, drop preprints; when off, keep them and flag them |
| `venue_tier` | CORE A*/A conferences + Q1 journals | Target tier used for ranking in Step 1 |
| `hardware` | 1x RTX 5090 (32 GB) | Feasibility limit for Step 8 |

Example: `year_from=2023, year_to=2026, min_citations=0, peer_reviewed_only=on` for a fast-moving topic where only recent peer-reviewed work counts.

---

## Pipeline

```mermaid
flowchart TD
    T["Topic + target (A/A* or Q1) + hardware"] --> P0["0. Pre-flight (MCPs, tools)"]
    P0 --> V["1. Venue ranking (CORE / SJR) & deadlines"]
    V --> S["2. Scope & channel split"]
    S --> L["3. Parallel literature agents + snowballing"]
    L --> VG["4. Citation VERIFICATION gate"]
    VG --> M["5. 7-column matrix, BibTeX, artefact registry"]
    M --> G["6. Gap discovery (4 channels + Gap A-E)"]
    G --> D["7. Benchmark datasets + links, metrics, baselines"]
    D --> E["8. Experiment plan (RTX 5090)"]
    E --> W["9. Deliverables: review, proposal, paper"]
```

The pipeline is **non-linear**. Skip any phase the user already has (venue chosen, dataset fixed, seed paper known) and mark it done in the project `STATE.md`.

---

## Step 0: Pre-flight
Check which tools are connected, then use the best available and fall back gracefully:

| Need | Preferred | Fallback |
|---|---|---|
| Semantic paper search | Consensus MCP (`mcp__claude_ai_Consensus__search`) | OpenAlex / arXiv / Semantic Scholar public APIs via `curl`, Hugging Face papers |
| Dataset search | Hugging Face MCP + `huggingface-datasets` skill | Dataset papers, Papers-with-Code style listings |
| Reference library | Zotero MCP (`zotero_*`) | `references.bib` + `.ris` for one-click import into Zotero/Mendeley |
| GPU feasibility | `hf-mem` skill, `nvidia-skills` | Manual VRAM estimate (weights + optimizer + activations + KV cache) |
| Shareable docs | Claude Docs MCP | Markdown files |

- Claude Code adds MCP servers with `claude mcp add` (or `/mcp`), not a Gemini config file. Consensus may already be a claude.ai connector.
- If an MCP needs sign-in that cannot be done in the current session, say so and use the fallback. Do not ask for tokens or codes.
- Zotero (optional): `uv tool install zotero-mcp`, set `ZOTERO_LOCAL=true`, enable Zotero > Settings > Advanced > "Allow other applications on this computer to communicate with Zotero", then call `zotero_authorize_local_writes` and ask the user to click "Always Allow". Cloud mode: set `ZOTERO_API_KEY` and `ZOTERO_LIBRARY_ID`.

---

## Step 1: Venue & deadline scouting
Run this early and in parallel with the literature review.
1. Classify the topic into venue families: vision (CVPR/ICCV/ECCV), ML (NeurIPS/ICML/ICLR), NLP (ACL/EMNLP/NAACL via ARR), applied AI (AAAI/IJCAI), medical imaging (MICCAI/ISBI/MIDL; journals MedIA, IEEE TMI, IEEE JBHI, npj Digital Medicine).
2. Get **current** deadlines from each official call-for-papers page with web search. Convert to absolute dates and time zone (AoE vs local).
3. Mark passed deadlines as **PASSED** and do not recommend them. Mark inferred dates **(verify)**.
4. Output a primary venue, 2–3 backups, one rolling-deadline Q1 journal, and the framing trade-off (for example "vision + clinical" vs "grounded NLG").
5. Save to `research/<slug>/00_venues.md`.

### Rank the venues (CORE for conferences, SCImago/JCR for journals)
Do not rank venues from memory. Look each one up, record the source URL, the edition or year of the ranking, and the date you checked.

- **Conferences:** use the CORE (ICORE) portal, https://portal.core.edu.au/conf-ranks/. Search by name or acronym and record the rank (A\*, A, B, C) and the ranking edition. CORE ranks conferences only, not journals.
- **Journals:** use SCImago, https://www.scimagojr.com/. Record the SJR **best quartile and the subject category** it applies to (for example Q1 in Computer Vision and Pattern Recognition vs Q1 in Radiology). If the user has Clarivate JCR access, record the JCR quartile as well and label which one is which.
- **Fit signal from the literature itself:** with OpenAlex, count which venues published the top-cited and most recent papers in the corpus (`primary_location.source.display_name`). A venue that repeatedly publishes your baselines is a strong fit.
- **Other signals (optional):** Google Scholar Metrics h5-index, acceptance rate, page limit, review model (single-stage, ARR cycle, journal), and OpenAlex source stats (`GET https://api.openalex.org/sources?search=<name>`, field `summary_stats`).

Produce a ranked table, then pick the best venue by **rank, then fit, then an open deadline**, not by rank alone:

| Venue | Type | CORE rank / SJR quartile (edition, category) | Fit (corpus papers published here) | Next deadline or rolling | Page limit | Status | Source and date checked |
|---|---|---|---|---|---|---|---|

Rules: include at least one A\* or A conference and one Q1 journal; the primary venue must have an open deadline; mark anything inferred as **(verify)**.

---

## Step 2: Scope and channel split
Capture topic, target tier, hardware (default 1x RTX 5090, 32 GB), and what is already known. Create `research/<slug>/` with `00_venues.md`, `01_literature/`, `02_gaps/`, `03_method/`, `04_proposal/`, `_agent_reports/` and a `STATE.md` ledger (phase checklist, decisions log, open questions).

Split the literature work into independent **channels**, one per agent, run **in parallel**:
1. **Core domain**: what the task is, prior work, datasets, baselines, clinical or physical constraints.
2. **SOTA method to adapt**: the strongest architecture in a nearby mature area (for example JEPA/I-JEPA/V-JEPA for self-supervised learning; radiology report generation for a new medical modality).
3. **Cross-domain inspiration**: how another field solves the analogous sub-problem (for example CT/MRI denoising for EEG-to-image noise reduction; endoscopic artefact handling).
4. **Mechanism grounding**: how the phenomenon actually works (neuroscience, biology, physics) so the pipeline is justified, not only empirical.
5. **Evaluation**: metrics and protocols, including ones imported from other disciplines. An empirical finding or a new evaluation method can itself be the novelty.

Default to 2 agents for a narrow topic and up to 4 for a broad one. Each agent writes `_agent_reports/<name>.md` and returns a complete report.

---

## Step 3: Evidence gathering and citation snowballing
### Quality-filter doctrine (from Saadh, adapted)
1. **Recency / year range:** use the run parameters `year_from` and `year_to` (default: current year - 5 to current year). Apply the same window in every source using the recipes below, so the sources stay comparable.
2. **Journal quartile ceiling:** `sjr_max: 3` for journals (Q1 to Q3). **This does not apply to conferences.** For A/A* conferences use venue tier and citation count instead, and flag preprints.
3. **Citations:** `citation_min: 5` by default.
4. **Exceptions:** relax the citation floor to 0 or 1 for current-year work; look up seminal or benchmark papers older than the window by title or DOI.
5. For Q1-only requests, keep the journal filter on and list conference papers separately.

### Search protocol
1. Check existing Consensus threads (`find_threads`, `get_thread`) before starting.
2. Use up to 3 `search` calls per agent, run **one at a time** (rate limits; wait about 30 s and retry once on a rate-limit error), `page_size` 30–100:
   - comparative studies: `[domain] [technique A] [technique B] comparative study`
   - state of the art: `[domain] state of the art models evaluation`
   - failure modes and benchmarks: `[domain] benchmarks limitations out-of-distribution`
3. For multi-step synthesis use `create_thread` with `skill: "literature-review"`, `mode: "deep"`, and `filters: {"year_min": <Y>, "sjr_max": 3, "cite_min": 5}` where journals are intended.
4. Corroborate with public APIs (no personal email in requests):
   OpenAlex and arXiv are first-class sources, used in every run alongside Consensus. Replace `Y1`/`Y2` with `year_from`/`year_to`.

   **OpenAlex** (`https://api.openalex.org`; no key needed; do not send a personal email). If the claude.ai OpenAlex connector is authorised in the session, prefer it; otherwise use the REST API:
   - Search with year range and citation floor:
     `/works?search=QUERY&filter=publication_year:Y1-Y2,cited_by_count:>4&sort=cited_by_count:desc&per-page=50&select=id,doi,title,publication_year,cited_by_count,type,primary_location,open_access,ids`
   - Snowball forward (papers that cite a seed): `/works?filter=cites:W<id>`. Snowball backward (papers the seed cites): `/works?filter=cited_by:W<id>`. Combine with `publication_year:` where needed.
   - Resolve a DOI: `/works/https://doi.org/10.xxxx/yyyy`. Page through results with `cursor=*`.
   - The venue is `primary_location.source.display_name`; open-access links are in `open_access.oa_url`.
   - Abstracts arrive as `abstract_inverted_index`; rebuild the text by ordering words by position.

   **arXiv** (`http://export.arxiv.org/api/query`; at most one request every 3 seconds):
   - Year range is a `submittedDate` filter in the form `[YYYYMMDDHHMM+TO+YYYYMMDDHHMM]`. Example for 2023 to 2026: `search_query=all:QUERY+AND+submittedDate:[202301010000+TO+202612312359]`.
   - Narrow by category with `cat:`, for example `cs.CV`, `cs.CL`, `cs.LG`, `eess.IV`, `eess.SP`, `q-bio.NC`. Add `&sortBy=submittedDate&sortOrder=descending` for the newest work.
   - Read the `<arxiv:comment>` and `<arxiv:journal_ref>` fields: comments often hold the code link and acceptance status ("accepted to ..."), and `journal_ref` or a DOI means a published version exists. Prefer the published version when citing.
   - arXiv items are preprints unless a published version is confirmed; flag them.

   **Semantic Scholar** (corroboration and citation counts): `https://api.semanticscholar.org/graph/v1/paper/search?query=QUERY&year=Y1-Y2&fields=title,year,venue,citationCount,externalIds,url,abstract&limit=25`.

   **Consensus:** pass `year_min` and `year_max` in `search`, and `year_min`/`year_max` inside `filters` for `create_thread`.

   De-duplicate across sources by DOI, then arXiv id, then normalised title. Keep the record with the most complete metadata.
5. **Snowball** backward (references) and forward (citing papers) from 2–4 seed papers to reach baselines and current SOTA.
6. Cite inline as `[1]`, `[2]`; keep exact URLs; reproduce any Consensus usage or upgrade message word for word at the end of the final response.

---

## Step 4: Citation verification gate (mandatory)
Nothing enters a proposal, paper or `.bib` as "verified" until it passes this gate.

**Dispatch the `reference-verifier` agent** (`.claude/agents/reference-verifier.md`) for this step. It is independent of whoever wrote the references, so it does not mark its own work. Run it:
1. after the literature review, on the matrix and `references.bib`;
2. again on any proposal or paper draft before it leaves your hands;
3. on `artefacts.md` and `benchmarks.md` for repo and dataset links.

For more than about 15 references, split them into batches and launch several verifiers **in the same message** so they run in parallel. Act on its `verification_report.md`: fix `CORRECTED` items from the source values, remove or replace `NOT FOUND` and `MISMATCH` items, and keep `UNVERIFIED` items marked **(verify)**. Do not tell the user a document is verified until the report shows no open `NOT FOUND` or `MISMATCH` items.

The rules below are what the agent applies, and what you apply when writing references yourself.
- Look up each reference by DOI, arXiv id, PubMed id or exact title. Confirm title, full author list, venue and year.
- **Copy** titles, authors and initials from the source record. Never paraphrase a title, and never guess author initials. If the source gives only a surname, write the surname.
- Items found only in a single aggregator record, or published in the last few months, are marked **(verify)** until a second source confirms them.
- Remove or flag anything that cannot be found. Do not keep a citation because it "sounds right".
- Record the result in `references.bib` notes (`VERIFIED: doi/arXiv/PubMed` or `VERIFY`).

---

## Step 5: 7-column synthesis matrix and library
For every curated paper, in this order:
1. **Citation and key** (`**[N] [Title](DOI/URL)**<br>*Authors* (Year, Venue)<br>Key: ...`)
2. **Limitations**
3. **Key findings** (quantitative where possible)
4. **Core contributions**
5. **Datasets available / used**
6. **Code / GitHub** (or `Not publicly released`)
7. **Future directions and research gaps**

Split into Part A (domain) and Part B (methods and evaluation) when more than one agent ran. Add a datasets table with a **paired-text column** for any generation task.

Library:
- Always write `references.bib` (and optionally `.ris`).
- With Zotero MCP connected: `zotero_write_capabilities`, then `zotero_manage_collection` (`create`, name `[Project] - [Topic]`), then `zotero_add_item` with DOIs or arXiv ids, `source_type: "doi"`, `if_exists: "file"`, `attach_mode: "auto"`, tags `[Domain]`, `[Key Method]`, then `zotero_get_collection_items` (`detail: "summary"`) to confirm items and PDFs.

---

### Step 5b: Artefact registry (code, weights, data) for every paper and baseline
A paper without a usable artefact is a weaker baseline. For each paper in the matrix, and always for the baselines you plan to beat, build `03_method/artefacts.md`:

| Paper key | Repo URL | Official? | Licence | Stars / last commit (date checked) | Framework and versions | Weights URL | Configs and scripts | HF model / dataset / Space | Archive DOI (Zenodo) | Reproduction status | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|

How to find them:
- The paper's abstract page, PDF footnotes and "Code availability" section; the arXiv `<arxiv:comment>`; the Hugging Face paper page, which lists linked models, datasets and Spaces and the GitHub repo.
- `gh search repos "<paper title>"` and `gh api repos/<owner>/<repo>` (read-only) for licence, `pushed_at`, stars and default branch.
- A README that cites the paper, plus Zenodo or Figshare DOIs for archived releases.

Rules:
- **Official** means the paper links to the repo, or the owner is an author or their lab. Mark reimplementations as unofficial.
- Record the licence and check it allows your use (research vs commercial, share-alike). Mark "no licence" as not reusable until clarified.
- Record `Reproduction status` as `not tested`, `runs`, or `matches reported number (<metric>, <value>)`. Never write "reproducible" without testing it.
- Pin the commit hash or release tag you intend to use. Record the last commit date, because stale repos break on new CUDA or PyTorch versions (relevant for Blackwell/RTX 5090).
- If no repo exists, write `Not publicly released`; do not guess a URL.

---

## Step 6: Gap discovery
Run all four channels, then merge and rank.
1. **Limitations mining:** cluster the recurring limitations and future-work statements across the matrix.
2. **SOTA adaptation:** which strong method (for example JEPA-style latent prediction, retrieval-augmented generation, PEFT) has not been applied here properly?
3. **Cross-domain transfer:** which technique from another field (denoising in CT/MRI, artefact removal in endoscopy) transfers to this signal or noise problem?
4. **Mechanism grounding:** does the biology, physics or clinical workflow suggest a pipeline that is justified by mechanism?

Also test each topic against Saadh's blueprint set and keep the ones that apply:
- **A. Out-of-distribution and cross-domain generalisation** (cross-centre, cross-device, cross-dataset)
- **B. Extreme real-world imbalance** (positives under 1 %)
- **C. Fine-grained attribution and explainability** (frame, region or token level)
- **D. Adversarial, noise and perturbation robustness**
- **E. Low-compute hybrid architectures** (rules or ontology plus compact neural models)

Score each candidate 1–5 on novelty, feasibility on 1x RTX 5090, and impact. Say where the novelty lives: method, empirical finding, evaluation or dataset. Verify novelty with one targeted search per candidate. Save to `02_gaps/gaps.md` with a recommended pick and a fallback.

---

## Step 7: Datasets, metrics, baselines
- **Harvest public benchmark datasets and their links from the literature itself.** Read the "Datasets" column, the data-availability statements and the experiments sections of the seed papers and baselines. Then add Hugging Face datasets and dataset papers. Save to `03_method/benchmarks.md`:

  | Dataset | Task | Link (landing page / DOI / HF id / Zenodo / Kaggle) | Papers in the corpus that use it (keys, count) | Size and modality | Official splits? | Licence and access (open / request form / gated / restricted) | Paired text? | Metrics and protocol used by baselines | Reported SOTA and source | Link checked (date) | Pitfalls |
  |---|---|---|---|---|---|---|---|---|---|---|---|

- Rank datasets by how many corpus papers use them: the most-used ones are the standard benchmarks reviewers expect. Prefer them as the primary evaluation set and add one secondary dataset for cross-dataset or cross-centre generalisation.
- Verify every link resolves (landing page loads, HF id exists, DOI resolves) and note the date. If a host is offline, record an archived copy if one exists, or mark it "unavailable".
- Use the **official splits and evaluation protocol** of the baselines so numbers are comparable; record patient-level vs frame-level splitting, since leakage inflates results.
- Record pitfalls: label noise, class imbalance, leakage between splits, device or centre shift, small test sets, licence limits on clinical or human data.
- Choose standard metrics for comparability, and add task-specific or clinical metrics. Evaluation methods imported from another discipline count as a contribution if justified.
- List the baselines to beat with their reported numbers and official repositories.

---

## Step 8: Experiment plan (single RTX 5090, 32 GB)
- Estimate VRAM with `hf-mem`. If it does not fit: bf16, gradient checkpointing, LoRA/QLoRA, smaller batches with accumulation, frozen encoders, frame or token budgeting.
- Adapt official repositories from seed papers instead of building from scratch; keep everything but the contribution as a faithful baseline.
- Follow Karpathy's recipe (https://karpathy.github.io/2019/04/25/recipe/): inspect the data, build an end-to-end skeleton with a dumb baseline, overfit one batch, then regularise, tune and squeeze, verifying at each step.
- Project layout: `configs/`, `data/`, `src/<pkg>/`, `scripts/`, `experiments/<date>_<name>/`, `tests/`, `paper/`; seeds fixed; at least 3 seeds with mean and standard deviation; experiment tracking (Trackio, Weights & Biases or TensorBoard); `REPRODUCE.md`.
- Map every planned result to the claim, figure or table it will support in the paper.

---

## Step 9: Deliverables
Under `research/<slug>/`:
1. `01_literature/<Topic>_Literature_Review.md`: executive summary, thematic breakdown, comparison, gaps, matrix.
2. `01_literature/Selected_Papers_Synthesis_Table.md`: the 7-column matrix and datasets table.
   Also `03_method/artefacts.md` (code, weights and repo registry), `03_method/benchmarks.md` (public benchmark datasets with verified links) and `00_venues.md` (ranked venue table with CORE / SJR sources).
3. `01_literature/references.bib` (and optional `.ris`).
4. `02_gaps/gaps.md` and `03_method/research-plan.md`.
5. `04_proposal/`: short IEEE-style proposal (about 2 pages) or paper sections.
6. Optional PDFs: `<Topic>_Review_Summary.pdf` and `Selected_Papers_Synthesis_Table.pdf` (A4 landscape).

### Writing
Before drafting, read the checklists the user supplied: Ramdas' stat-ML checklist, Langley, Lipton, Gent and Walsh, Mitchell and Levesque, JMLR formatting errors, Goldreich, Peyton Jones, and the mathematical-writing guides. Lead with the contribution, make every claim traceable to a result, report variance, tune baselines as hard as the method, and state limitations. For proposals, use IEEE numbered references that have passed Step 4.

### Landscape PDF export (Windows)
- Render HTML with `@page { size: A4 landscape; margin: 12mm 10mm; }`, `table { width: 100%; border-collapse: collapse; table-layout: fixed; }`, `thead { display: table-header-group; }`, `tr { page-break-inside: avoid; }`.
- Compile with headless Chrome or Edge:
  ```powershell
  & "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="<Topic>_Review_Summary.pdf" "summary.html"
  & "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="Selected_Papers_Synthesis_Table.pdf" "table_only.html"
  ```
- Fallback: `uv run --with reportlab python`.

---

## Operating rules
- Run search-heavy work in parallel agents; do not poll them, you are notified when they finish.
- Keep `STATE.md` current after each phase.
- Never fabricate citations, results or venue dates. Unknown means "unknown".
- Treat user data and project details as private; do not put them in external search queries.
