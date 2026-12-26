---
name: gapforge-research-workflow
description: >-
  End-to-end research workflow that turns a topic and a target venue into a verified literature review,
  ranked research gaps, a falsifiable hypothesis, an experiment plan and shareable documents.
  Locks the venue and its rules first, ranks sources by ICORE (conferences) and SJR quartile
  (journals), reads key papers in depth, audits evaluation leakage, checks novelty against papers and
  code repositories, vets user-suggested techniques, verifies every citation, and exports review,
  matrix, proposal and one-page brief (Markdown + PDF).
metadata:
  author: Hassan
  version: "1.0.0"
  derived_from:
    - "saadhs-research-workflow v1.3.0 by Saadh (GitHub: SaadhJawwadh)"
    - "hassan-research-workflow v2.1.0"
---

# GapForge: from topic to verified gap, hypothesis and plan

> **Credits.** Built on **Saadh's Research Workflow** (v1.3.0, https://github.com/SaadhJawwadh/Skills-library/blob/main/saadhs-research-workflow.md): the quality-filter doctrine, the 7-column synthesis matrix, the Gap A-E blueprints, the Zotero steps and the landscape-PDF export. It also builds on **Hassan's Research Workflow v2.1.0**: venue scouting, parallel channels, the citation gate, four gap channels, artefact registry and the single-GPU plan. Check the upstream licence before redistributing.
>
> **New in GapForge (from a full Interspeech 2027 run):**
> - venue-rule lock and track choice;
> - tier-first source ranking (ICORE / SJR);
> - deep-read protocol with read-depth marks;
> - evaluation-leakage audit;
> - prior-art checks in code repositories;
> - a verdict table for techniques the user suggests;
> - a falsifiable hypothesis template;
> - a full proposal template and a one-page idea brief;
> - tested tooling recipes for Windows.

---

## Run parameters
Set these at the start of every run. Ask only for the missing ones and record the final values in `STATE.md`.

| Parameter | Default | Meaning |
|---|---|---|
| `topic` | required | Research topic or task |
| `target` | required | Venue and track (e.g. "Interspeech 2027 special session X" or "main track"), or "find one" |
| `year_from` / `year_to` | current year - 5 / current year | Window applied to every source |
| `older_exception` | on | Seminal or benchmark papers older than the window, looked up by title or DOI |
| `min_citations` | 5 | 0-1 for current-year papers |
| `tier_priority` | ICORE A*/A conferences + Q1/Q2 journals | Ranked first in every list; lower tiers kept only when they carry unique evidence |
| `peer_reviewed_only` | off | When off, keep preprints and flag them |
| `hardware` | 1x RTX 5090 (32 GB) | Feasibility limit; confirm the GPU is on the machine actually used |
| `deadline` | from the call for papers | Drives the timeline and gates |

---

## Pipeline
```mermaid
flowchart TD
    A["Topic + target venue/track"] --> P0["0. Pre-flight: tools, privacy"]
    P0 --> V["1. Venue lock: rules, dates, track, tiers"]
    V --> S["2. Scope + channels (incl. user-suggested techniques)"]
    S --> L["3. Tier-first evidence gathering"]
    L --> R["4. Deep reading + leakage audit"]
    R --> VG["5. Citation verification gate"]
    VG --> M["6. Matrix, library, artefacts, datasets"]
    M --> G["7. Gaps + novelty checks (papers AND repos)"]
    G --> H["8. Falsifiable hypothesis"]
    H --> PL["9. Plan: experiments, controls, gates, timeline"]
    PL --> D["10. Deliverables: review, table, proposal, one-pager, PDFs"]
    D --> Q["11. Hand-over checks"]
```
The pipeline is non-linear: skip phases the user already has and mark them done in `STATE.md`. Iterate gaps → hypothesis whenever new evidence arrives.

---

## Step 0: Pre-flight
| Need | Preferred | Fallback |
|---|---|---|
| Semantic search (peer-reviewed) | Consensus MCP `search` | OpenAlex REST, Semantic Scholar |
| Preprints, full text, Q&A on PDFs | alphaXiv MCP (`discover_papers`, `answer_pdf_queries`, `lookup_paper`) | arXiv API, direct PDF |
| Venue data, abstracts, DOIs | OpenAlex connector (if authorised) | OpenAlex REST (keyless budget is shared and small) |
| DOI and metadata checks | Crossref, doi.org (`Accept: text/x-bibliography`) | OpenAlex `/works/doi:` |
| Conference rank | ICORE portal (scrape, recipe below) | none: mark "(verify)" |
| Datasets | Zenodo records API, Hugging Face | dataset papers |
| Reference library | Zotero MCP | `references.bib` + `references.ris` |
| PDF export | headless Chrome or Edge | reportlab |

- If a connector needs sign-in that the session cannot do, say so and use the fallback. Never ask for tokens or codes.
- **Privacy:** never put the user's name, email or project details in external queries or request headers. Leave contact lines in shareable documents blank for the user to fill.
- Do not request an OpenAlex API key on the user's behalf (it needs their email).

---

## Step 1: Venue lock
1. **Read the official call for papers and author instructions.** Record in `00_venues.md`:
   - dates with time zone, marking unknowns "(verify)";
   - the page limit and the extra pages allowed for references and disclosures;
   - the template; whether review is double blind;
   - the arXiv policy and the AI-use disclosure requirement;
   - **every desk-rejection rule** (e.g. "entirely AI-written", "non-existent references", "missing disclosure", wrong template);
   - author-list lock and reviewer duties.
2. **Track choice.** Compare a special session against the main track:
   - topic fit;
   - likely reviewers (organisers' expertise);
   - competition from organisers' own groups;
   - whether review and proceedings are the same.

   Recommend one and let the user decide.
3. **Rank venues.** Never rank from memory.
   - **Conferences:** ICORE portal (recipe in the appendix). Record rank and edition. Note "Multiconference" or unranked entries as they are.
   - **Journals:** SJR best quartile and subject category. Consensus `sjr_max` gives a quartile filter.
   - **Fit:** count which venues published the corpus's papers (OpenAlex `primary_location.source.display_name`).
4. **Organisers and key groups:** note who they are and what they published. It shapes framing and reviewers.

---

## Step 2: Scope and channels
Create `research/<slug>/` with:
- `00_venues.md`;
- `01_literature/`, `02_gaps/`, `03_method/`, `04_proposal/`, `_agent_reports/`;
- `STATE.md`: parameters, phase checklist, decisions log, open questions.

Channels (run in parallel when agents are allowed; otherwise run the searches in parallel batches):
1. **Core domain:** task, prior work, datasets, baselines.
2. **Evaluation and failure modes:** leakage, shortcuts, metric critiques, challenge results. This is often where the real gap is.
3. **SOTA method to adapt:** e.g. JEPA-style latent prediction, foundation models, conformal methods.
4. **Cross-domain transfer:** how a neighbouring field solves the analogous sub-problem.
5. **Mechanism grounding:** physiology, physics or workflow facts that justify the design.
6. **User-suggested techniques:** each technique the user names (e.g. "JEPA? attention? SNN? augmentation?") gets its own targeted searches and a verdict (Step 7).
7. **Deployment and use:** what the end user experiences, e.g. harm when the system is wrong. Safety and decision framing are often unclaimed.

---

## Step 3: Tier-first evidence gathering
**Filters (Saadh doctrine, adapted):**
- Window `year_from`-`year_to`.
- Journals: `sjr_max: 2` when Q1/Q2 is asked for, otherwise 3.
- Conferences: rank by ICORE, not by journal quartile.
- `citation_min` 5, relaxed to 0-1 for the current year.
- Seminal exceptions by title or DOI.

**Searches (fire independent ones in the same turn):**
1. **Consensus:** at most 3 `search` calls per run, `page_size` 50-100. Run them **one or two at a time**, because parallel calls hit the rate limit; on an error, wait about 30 s and retry. Query patterns:
   - `[domain] [technique A] [technique B] comparative study`;
   - `[domain] state of the art evaluation`;
   - `[domain] benchmarks limitations out-of-distribution`.
2. **alphaXiv `discover_papers`:** one broad call per facet, keywords copied from the user's words; `published_after` only for a real boundary.
3. **OpenAlex REST, for venue tiers and abstracts:** search 2-5 queries with `per-page=200`, then filter venues against the A*/A list. Recipes in the appendix.
4. **Web search:** for very recent items, code repositories, challenge reports and CFP pages. Use "extended" mode only when standard results are thin.
5. **Snowball** from 2-4 seed papers: references and citing papers.

**Ranking rule for what to read:** A*/A conference and Q1/Q2 journal papers first. Then the most recent strong preprints, which must be flagged. Then everything else, only if it is unique evidence.

**Record what was actually read.** If a long tool output is saved to a file, parse it (titles, venues, years, links) and state what portion was read.

---

## Step 4: Deep reading and leakage audit
- **Read the 10-20 most important papers in depth.** Use `answer_pdf_queries` with every question for one paper batched into one call. Standard questions:
  1. Method in one paragraph.
  2. **Evaluation split** (within-trial, cross-trial, cross-subject, leave-stimulus-out) and the main numbers per split.
  3. Datasets, code and licence.
  4. Stated limitations.
- **Mark read depth in every table:** **F** = main sections and tables read; **R** = repository README read; **A** = abstract or record only. Never describe an A item beyond its abstract.
- **Leakage and shortcut audit.** For each headline number, ask:
  - Is it from a split that shares trials, subjects or stimuli between train and test?
  - Would audio-only, shuffled-input or circular-shift sham controls break it?

  Record inflated numbers as inflated. This alone can be a gap.
- **User-supplied papers:** read them, then say plainly what transfers. A vision paper may offer one transferable idea, not a method to copy.

---

## Step 5: Citation verification gate (mandatory)
- **Look up each item:**
  - arXiv: batch the `id_list` API over https, about 10 ids per call;
  - DOI: Crossref, in small batches (large parallel batches return empty);
  - otherwise: OpenAlex record.
- **Copy** titles, authors and venues from the source. Never guess initials. If only an aggregator record exists, mark it `VERIFY` or "Authors not retrieved".
- `references.bib` notes: `VERIFIED: arXiv` / `VERIFIED: Crossref` / `VERIFY: reason`.
- **Run an independent verifier** if one exists (e.g. a `reference-verifier` agent). If it does not, say the check was done by the same agent that wrote the references.
- **Cross-check script:** every in-text `[n]` must exist in the reference list, and every reference must be cited (recipe in the appendix).
- Never call a document "verified" while `VERIFY` items remain; give their count.

---

## Step 6: Matrix, library, artefacts, datasets
**7-column matrix** (`Selected_Papers_Synthesis_Table.md`):
1. Citation & key, with tier (e.g. "Interspeech 2026 (ICORE A)", "J. Neural Eng. (Q1)", "preprint") and read depth.
2. Limitations.
3. Key findings, quantitative and **with the split named**.
4. Core contributions.
5. Datasets.
6. Code / GitHub, or `Not publicly released`.
7. Future directions & gaps.

**Library:**
- `references.bib`, plus `references.ris` generated from it (awk recipe in the appendix).
- Zotero if connected.

**Artefacts** (`03_method/artefacts.md`): repo URL, official or not, licence ("no licence" = not reusable yet), last push date (via `api.github.com/repos/...`), weights, reproduction status (`not tested` unless tested).

**Datasets** (`03_method/benchmarks.md`):
- landing page or DOI, checked to load on a stated date;
- size, licence, access (open / request / login);
- splits, pitfalls (leakage, gaze or audio shortcuts, repeated stimuli), and which corpus papers use it.
- For Zenodo, use `https://zenodo.org/api/records/<id>`. If a dataset page needs login, say access is unverified.

---

## Step 7: Gaps and novelty
1. **Mine** recurring limitations and future-work statements.
2. **Run the four channels:** SOTA adaptation, cross-domain transfer, mechanism grounding, evaluation/deployment.
3. **Test against Saadh's blueprints:**
   - A. Out-of-distribution and cross-domain generalisation.
   - B. Extreme imbalance.
   - C. Attribution and explainability.
   - D. Noise, adversarial and perturbation robustness.
   - E. Low-compute hybrid architectures.
4. **Score** each candidate 1-5 on novelty, feasibility (hardware and deadline) and impact. Say where the novelty lives: method, empirical finding, evaluation or dataset.
5. **Novelty check for every candidate:**
   - one targeted paper search, plus a web search for **code repositories, challenge reports and very recent preprints**;
   - a repo without a paper can still pre-empt you, so record it as prior art;
   - report "not found" as evidence, not proof.
6. **Technique verdict table** for every user-suggested technique:

   | Technique | Already done here? (cite) | What was not found | Verdict: contribution / component / follow-up / avoid |
   |---|---|---|---|

   Typical outcomes: "a new attention block = component, not contribution"; "already done for task X, not for task Y".
7. **Honest verdict on stacking.** Several techniques in a short paper usually read as unfocused. Recommend one claim, with the others as components or future work.
8. Save to `02_gaps/gaps.md` with a recommended pick and a fallback.

---

## Step 8: Falsifiable hypothesis (`02_gaps/hypothesis.md`)
Template:
1. **One-sentence claim:** a mechanism plus a payoff, e.g. "X fails because Y; fixing Y gives Z at the same cost or risk".
2. **Evidence table:** observation, source, tier. Flag the preprints.
3. **Hypotheses H1..Hn.** For each, give:
   - the question;
   - a **prediction with a threshold fixed before running**;
   - the comparison (baseline, same data and compute);
   - what is reported **if it fails**.
4. **Honest expectation:** where prior evidence suggests a smaller effect than hoped, say so with the reason.
5. **Controls:** strict splits (hold out subjects *and* stimuli where possible), shortcut controls, matched baselines, listener- or subject-level statistics.
6. **Feasibility table:** cost, risk and fallback per item. Order the work so a minimum paper exists early.
7. **What to use from the user's ideas,** each with a one-line reason.

---

## Step 9: Plan (`03_method/research-plan.md`)
- **Method pipeline:** steps and equations in plain notation.
- **Guarantees:** state what any guarantee covers and what it does not.
- **Data table:** licence, access and pitfalls. **Splits** and **seeds** (at least 3).
- **Baselines:** policies and models. **Metrics:** task, quality, safety, invariance.
- **Experiments:** each mapped to the hypothesis and to the table or figure it will support.
- **Compute estimate,** marked "not measured".
- **Timeline to the deadline with stop-or-go gates:**
  - Gate A: read the closest prior work in full in week 1.
  - Gate B: a pilot measuring the core effect in week 2.
  - Freeze results about 2 weeks before the deadline; authors write; a final compliance check.
- **Risks and mitigations;** a fallback idea.

---

## Step 10: Deliverables
Under `research/<slug>/`:

| File | Audience | Content |
|---|---|---|
| `01_literature/<Topic>_Literature_Review.md` + `<Topic>_Review_Summary.pdf` | authors | How the review was done (sources, filters, deviations, read depth), thematic sections, gap table (blueprints A-E), ranked ideas, technique verdicts, numbered references |
| `01_literature/Selected_Papers_Synthesis_Table.md` + `.pdf` (A4 landscape) | authors | 7-column matrix |
| `01_literature/references.bib` / `.ris` | authors | Verified library with notes |
| `02_gaps/gaps.md`, `02_gaps/hypothesis.md` | authors | Ranked gaps; falsifiable hypothesis |
| `03_method/benchmarks.md`, `artefacts.md`, `research-plan.md` | authors | Data, code, plan |
| `04_proposal/Research_Proposal.md` + `.pdf` (A4 portrait) | co-authors | Full proposal (structure below) |
| `04_proposal/Idea_Brief_One_Pager.md` + `.pdf` | outsiders | One-page idea brief (rules below) |

**Proposal structure:**
0. Summary.
1. Background and problem, with the motivating numbers.
2. Related work by theme, with tiers, ending in a "how we differ from the closest work" table.
3. Gaps.
4. Hypotheses and research questions (table with thresholds and fallbacks).
5. Method.
6. Experimental plan: data, splits, baselines, metrics, controls, experiments, statistics.
7. Compute and timeline with gates.
8. Expected outputs: projections clearly labelled, a page budget for the paper, contributions, artefacts, and the outcome-to-paper map.
9. Risks and fallback.
10. Venue compliance.
11. References, keeping the review's numbers where shared; skipped numbers are fine.

**One-page idea brief:**
- **For:** people outside the field.
- **Tone:** an article, not a poster. No recruitment language unless asked.
- **Sections:** the problem; where the field stands (2-3 striking, sourced facts and one small table); our idea (2-3 high-level directions); why now; what success looks like.
- **Leave out:** method details, hypotheses, thresholds, dataset names, timeline and the closest competitors.
- **Fit:** must be exactly one A4 page; check the page count.
- **Double-blind note:** share privately; do not post it publicly with names while the paper is under review.

**Writing rules:**
- Label every number not measured as *projection*, *threshold* or *our arithmetic*.
- "Not found" ≠ "does not exist".
- For anything sent to others, start the hand-over message with "Written for: ...".
- The paper itself is written by the authors when the venue forbids AI-written papers. These documents are planning material.

---

## Step 11: Hand-over checks
- **Citations:** cross-check passes (no missing or uncited numbers); `VERIFY` count reported.
- **PDFs:** page count checked (`/Count` in the PDF); one screenshot checked visually.
- **`STATE.md`:** updated with decisions, open questions and what remains unverified.
- **Consensus:** if any Consensus result carried a usage or upgrade message, repeat it word for word at the end of the response.
- **Open decisions:** end with the questions only the user can answer, e.g. accept the hypothesis? Track? Where is the GPU?

---

## Operating rules
- Never fabricate citations, results, dates or ranks. Unknown means "unknown".
- Run independent searches and reads in parallel; respect rate limits (Consensus, arXiv one request per 3 s, OpenAlex keyless budget).
- Delete only files you created; ask before touching anything else.
- Keep user data private: no names or emails in external requests.

---

## Appendix: tested tooling recipes (Windows, Git Bash and PowerShell 5.1)

**ICORE rank lookup** (scrape the portal; one request per acronym, in parallel):
```bash
for a in INTERSPEECH ICASSP NeurIPS ICML ICLR AAAI IJCAI; do curl -sm 40 "https://portal.core.edu.au/conf-ranks/?search=$a&by=acronym&source=all&sort=arank&page=1" -o "$a.html" & done; wait
for a in INTERSPEECH ICASSP NeurIPS; do tr -d '\r' < $a.html | tr '\n' ' ' | sed 's/<tr/\n<tr/g' | grep -i "<td[^>]*>[[:space:]]*$a[[:space:]]*</td>" | sed 's/<[^>]*>/|/g; s/[[:space:]]\+/ /g; s/|[ |]*|/|/g'; done
```
For names that are not acronyms (e.g. ACM MM), use `by=all&source=ICORE2026&search=Multimedia`.

**OpenAlex** (keyless; do not send an email):
- Venues for a topic: `https://api.openalex.org/works?search=<q>&filter=from_publication_date:2024-06-01&per-page=200&select=display_name,publication_year,primary_location,cited_by_count,doi`
- The type filter uses `type:article|conference-paper`, not `proceedings-article`.
- One abstract: `--data-urlencode "search=<title>" --data-urlencode "select=display_name,doi,primary_location,abstract_inverted_index"`.
- **PowerShell 5.1 `ConvertFrom-Json` fails on inverted indexes** (case-duplicate keys). Rebuild with awk:
```bash
sed 's/.*"abstract_inverted_index": {//; s/}, "publication_year.*//; s/}}.*//' f.json | grep -oE '"([^"\\]|\\.)*": \[[0-9, ]+\]' | awk -F'": \\[' '{w=substr($1,2); gsub(/\]/,"",$2); n=split($2,P,", "); for(k=1;k<=n;k++) print P[k]"\t"w}' | sort -n | cut -f2 | tr '\n' ' '
```

**arXiv verification** (batch; use https):
```bash
curl -sm 60 "https://export.arxiv.org/api/query?id_list=ID1,ID2,ID3&max_results=20" -o a.xml
awk 'BEGIN{RS="<entry>"} NR>1{match($0,/<id>[^<]+<\/id>/);id=substr($0,RSTART+4,RLENGTH-9);match($0,/<title>[^<]+<\/title>/);t=substr($0,RSTART+7,RLENGTH-15);gsub(/\n */," ",t);match($0,/<published>[^<]+/);p=substr($0,RSTART+11,10);print id" | "p" | "t}' a.xml
```

**Crossref by title:** `curl -sm 40 -G https://api.crossref.org/works --data-urlencode "query.bibliographic=<title author year>" --data-urlencode rows=1 --data-urlencode "select=DOI,title,container-title,volume,page,author"`

**Citation cross-check** (Markdown with a `## References` section of `n. ...` lines):
```bash
refs=$(awk '/^## References/{r=1;next} r && /^[0-9]+\. /{sub(/\..*/,"");print}' f.md | sort)
body=$(awk '/^## References/{exit}{print}' f.md | grep -oE '\[[0-9][0-9, -]*\]' | tr -d '[]' | tr ',' '\n' | tr -d ' ')
cited=$(for t in $body; do if [[ $t == *-* ]]; then seq ${t%-*} ${t#*-}; else echo $t; fi; done | sort -u)
comm -23 <(echo "$cited") <(echo "$refs")   # cited but missing
comm -13 <(echo "$cited") <(echo "$refs")   # listed but uncited
```

**Saved tool outputs** (JSON array of `{type,text}`): in PowerShell, `((Get-Content f -Raw | ConvertFrom-Json) | % { $_.text }) -join "`n"`, then regex out `[n] [Title](url) (authors, year, citations, venue)`.

**BibTeX to RIS:** an awk pass over one-line BibTeX entries that maps `article`→`JOUR`, `inproceedings`→`CPAPER`, `misc` with eprint→`PREPRINT`, and writes `TI/AU/JO/T2/PY/VL/SP/EP/DO/UR/N1`.

**Markdown to PDF:**
- Convert to HTML with a small converter that supports headings, tables, **nested lists**, bold, italics, code and links, and that **keeps ordered-list numbers** (`<li value="n">`), so reference lists that skip numbers stay correct.
- CSS:
  - tables: `table{width:100%;border-collapse:collapse;table-layout:fixed} thead{display:table-header-group} tr{page-break-inside:avoid}`;
  - pages: `@page { size: A4 landscape; margin: 12mm 10mm; }` for tables, `A4` portrait for proposals and briefs.
- Print and check:
```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --disable-gpu --no-pdf-header-footer --user-data-dir="<tmp-profile>" --print-to-pdf="<out.pdf>" "file:///<in.html>"
grep -a -o '/Count [0-9]*' out.pdf | head -1          # page count
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --hide-scrollbars --window-size=794,1123 --screenshot="<shot.png>" "file:///<in.html>"
```
- Use a separate `--user-data-dir` per parallel Chrome call. If the PDF viewer tool needs poppler and it is missing, check the screenshot instead.

**Known pitfalls from past runs:**
- `cd` in Bash may reset between calls: use absolute paths.
- Background jobs in a subshell lose relative paths: `cd` inside the same command.
- alphaXiv `lookup_paper` does not index most non-arXiv conference papers: fall back to OpenAlex abstracts.
- Dataset portals behind institutional login cannot be checked automatically: say so.
