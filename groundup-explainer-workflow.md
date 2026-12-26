---
name: groundup-explainer-workflow
title: "GroundUp: explain a research area from first principles"
version: 1.0.0
author: Hassan
created: 2026-12-26
companion: gapforge-research-workflow.md (run GapForge first if the literature has not been reviewed yet)
output: one self-contained HTML file (story format, diagrams, small interactive demos) plus a fact sheet
---

# GroundUp: explain a research area from first principles

Use this when you (or a new team member) need to understand a research area well enough to work in it: the physical world behind the data, how the datasets were collected, how the methods work, what each paper got wrong, and where a project fits. The result is a single HTML file that reads like a story, goes from known to unknown, and never states a fact it cannot source.

## 0. Run parameters (fill in before starting)
| Parameter | Example | Notes |
|---|---|---|
| `topic` | EEG-based selective listening | One line |
| `reader_knows` | ML: classification, seq2seq, contrastive learning | What can be used as a bridge |
| `reader_new_to` | neuroscience, EEG hardware, audiology | What must be built from zero |
| `datasets` | KUL, DTU, Jehn TH/HA, AASD, SparrKULee | With record IDs (Zenodo, OpenNeuro, PhysioNet...) |
| `papers` | synthesis table / review file | Reuse GapForge output if it exists |
| `project` | proposal file | So the story can end with "where we fit" |
| `out_dir` | `research/<project>/05_explainer/` | |
| `length` | 12-15 chapters | Long is fine; navigation makes it usable |

## 1. Pipeline
### Step 1. Reader profile and bridge map
1. Write two lists: concepts the reader already owns, concepts they lack.
2. For every new concept, pick a bridge from the known list (for example "TRF = a learned 1-D convolution kernel", "match-mismatch = CLIP for brain and speech", "trial fingerprint = data leakage between frames of the same video").
3. Order the chapters so that every chapter uses only concepts introduced earlier or bridged on the spot.

### Step 2. Collect primary sources (facts first, prose later)
- **Datasets:** read the official record of each dataset, not a paper that summarises it.
  - Zenodo: `curl -sL https://zenodo.org/api/records/<id>` returns JSON with title, creators, licence, description and files. Strip HTML from `metadata.description`.
  - Others: OpenNeuro (`dataset_description.json`, README), PhysioNet pages, the dataset paper.
  - Dataset papers: Crossref `https://api.crossref.org/works/<doi>` often includes the abstract.
- **Papers:** reuse the GapForge synthesis table (limitations, key numbers, split used). Mark read depth: full text, README, abstract only.
- **Code:** GitHub API `https://api.github.com/repos/<owner>/<repo>` for licence and activity.
- Use only generic research terms in external queries; never project or personal details.

### Step 3. Build a fact sheet (`facts.md` next to the HTML)
One row per fact, with its source. Required fields per dataset:

| Field | Question it answers |
|---|---|
| Who and where | lab, country, room (soundproof? shielded?) |
| Participants | number, age, hearing status, language |
| Task | what people actually did (listened? read? pressed buttons? answered questions?) |
| Stimuli | type, language, talkers, duration, preprocessing (e.g. silences cut) |
| Presentation | earphones, HRTF, loudspeakers, rooms, level |
| Equipment | amplifier brand and model, electrodes, channel count, extra channels (EOG, mastoids, audio) |
| Signal settings | recording rate, online filters, impedance limits, released rate and preprocessing |
| Trial structure | trials per person, trial length, repeats, single-talker blocks, counterbalancing |
| Size and format | hours, file format, file sizes |
| Licence and access | open, non-commercial, share-alike, login |
| Known issues | stated by the authors or found by later papers (leakage, gaze, audio shortcuts) |

Rules:
- If two statements disagree (for example "8196 Hz" and "8192 Hz" in one record), keep both and say which is standard.
- If a fact is missing, write "to confirm" in the HTML. Never fill a gap with a plausible guess.
- Separate the dataset's own claims from claims by other papers ("15 h in total, per CoupleFlow's count").

### Step 4. Story arc (chapter template)
| Part | Chapters | Purpose |
|---|---|---|
| I. The world | the everyday problem; the physical or biological basis; the measurement device; the key effect | Why the problem exists and what signal makes it solvable |
| II. The data | how an experiment is run; dataset cards; side-by-side table | What the numbers in papers are computed on |
| III. The methods | method families mapped to known ML; evaluation traps | How decoding works and how it fails |
| IV. The field | paper by paper (idea, result, limitation); the key tension | What is solved, what is not |
| V. Our work | our idea as a story; positioning table; risks and checks; learning path; glossary | Where the project fits and what to do next |

Each chapter: a hook (one concrete situation), the concept, one bridge box, one visual, one "pitfall" box if relevant, and a one-line takeaway.

### Step 5. Visuals and demos
- **Inline SVG, no external libraries**, so the file works offline and survives being emailed.
- At least: a scene figure (the problem), a pipeline figure (the physical chain), a sensor or setup map, a protocol timeline for one dataset, a method-family figure, a split or leakage figure, one chart built from published numbers (labelled "plotted by us"), and the project's architecture figure.
- **Small interactive demos** (vanilla JS) for the two or three ideas that are easiest to get by playing: for example evidence vs window length, and a break-even slider. Rules:
  - Label synthetic data as synthetic.
  - Calibrate the default settings so the toy roughly matches the real numbers, and say so ("about 55/76/85% vs 58/68/81% reported").
  - Seed the random generator so screenshots are reproducible.
- Colour code consistently (one colour per paper family, one per box type) and keep a legend.

### Step 6. Paper-by-paper section
For every paper: name, venue or "preprint", **idea** (one line), **result** (numbers exactly as reported, with the split), **limitation** (the most important one, in plain words). Group by family. Say "(abstract only)" where that is all that was read, and then say little.

### Step 7. Positioning
- A short narrative: setting, problem, idea, why it is hard, what is new.
- A comparison table with the 4-6 properties that matter (one row per closest work, our row highlighted).
- Risks with the check that detects each one and the fallback.

### Step 8. Checks before handing over
1. **Every number traced:** search the HTML for digits and confirm each against `facts.md` or the cited paper.
2. **No invented specifics:** brands, channel counts, rates, languages, ages only where a source says so.
3. **Render check:** open the file in headless Chrome and screenshot each chapter. Headless Chrome ignores anchors and smooth scrolling, so render one chapter at a time by hiding the others with injected CSS:
   ```
   sed "s#</style>#nav,header.hero{display:none} main{margin-left:0} section{display:none} #c6{display:block}</style>#" in.html > tmp.html
   chrome --headless=new --hide-scrollbars --window-size=1100,1500 --virtual-time-budget=3000 --allow-file-access-from-files --user-data-dir=<tmp-profile> --screenshot=c6.png file:///<abs>/tmp.html
   ```
4. **Demo check:** read demo outputs with `--dump-dom` and grep the result text, for a few slider settings.
5. **Overlaps:** look for SVG labels that collide; anchor labels with `text-anchor` instead of nudging.
6. **Language:** plain words, short sentences, every acronym expanded once, glossary covers every term used.

## 2. Operating rules
- Facts before prose. If it is not in the fact sheet, it does not go in the HTML.
- Known to unknown: never use a term before it is introduced or bridged.
- Quote numbers with their condition (dataset, split, window length).
- Label our own estimates and plots as ours.
- Keep the file self-contained: inline CSS, SVG and JS; relative links only to files in the same project (for example the architecture SVG).
- The explainer is for learning. A paper written from it must still be written by the authors.

## 3. Deliverables
| File | Content |
|---|---|
| `05_explainer/<Topic>_From_First_Principles.html` | The explainer |
| `05_explainer/facts.md` (optional but recommended) | Fact sheet with sources |
| Screenshots (scratch only) | Render checks |

## 4. HTML skeleton
```
<nav> parts and chapter links </nav>
<main>
  <header class="hero"> title · one-paragraph promise · who it is for · sourcing note </header>
  <section id="c1"> chapter number · title · hook · concept · bridge box · figure · takeaway </section>
  ...
  <section id="cN"> glossary A to Z </section>
  <p class="small"> sources </p>
</main>
<script> demos (seeded random, no libraries) </script>
```
Box types used in the reference file: `analogy` (blue), `key` (gold), `pit` (red, pitfalls), `ml` (violet, ML bridges), `ours` (green, our project).

## 5. Reference implementation
`research/selective-listening-is2027/05_explainer/Selective_Listening_From_First_Principles.html` (14 chapters, 9 inline figures, 2 demos, written 26 Dec 2026).
