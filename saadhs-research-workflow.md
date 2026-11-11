---
name: saadhs-research-workflow
description: >-
  Saadh's universal academic literature review and Zotero integration workflow across any scientific,
  engineering, medical, or humanities domain. Includes automatic MCP onboarding and setup guidance
  for Consensus and Zotero, dispatches deep semantic search and citation snowballing, verifies local
  Zotero write authorizations, batch-imports curated peer-reviewed papers with open-access PDFs into
  dedicated collections, synthesizes thematic paradigm analyses and solvable research gaps, and exports
  publication-grade Markdown tables and landscape PDF summaries.
metadata:
  author: Saadh
  version: "1.3.0"
---

# Saadh's Research Workflow: Universal Literature Review & Zotero Pipeline

A standardized, rigorous, domain-agnostic agentic protocol for conducting exhaustive academic literature reviews, organizing reference libraries in Zotero, extracting empirical research gaps, and compiling publication-grade synthesis deliverables in any domain.

---

## High-Level Pipeline Architecture

```mermaid
flowchart TD
    A["User Topic & Domain Scope"] --> Pre["0. MCP Pre-flight & Guided Setup"]
    Pre --> B["1. Domain Scoping & Parameterization"]
    B --> C["2. Consensus Discovery & Snowballing"]
    C --> D["3. Zotero Write Verification & Auth"]
    D --> E["4. Collection Provisioning"]
    E --> F["5. Batch Ingestion & PDF Retrieval"]
    F --> G["6. 7-Column Paper Synthesis Matrix"]
    G --> H["7. Empirical Research Gap Blueprint"]
    H --> I["8. Multi-Format Deliverables (MD + Landscape PDFs)"]
```

---

## Step 0: MCP Pre-Flight Verification & Guided Onboarding

Before executing the research workflow, the agent inspects the system environment. If either **`consensus`** or **`zotero`** MCP server is missing or disconnected, the agent guides the user through one-time onboarding:

### 1. Consensus MCP Setup
- **Role:** Relevance-ranked semantic search over 400M+ peer-reviewed papers (PubMed, Semantic Scholar, OpenAlex), automated citation snowballing, and multi-step synthesis.
- **Verification:** Check if `consensus` is present in active MCP servers.
- **If Not Connected:** Guide the user to add the following block to `~/.gemini/config/mcp_config.json`:
  ```json
  "consensus": {
    "command": "npx",
    "args": ["-y", "mcp-remote", "https://mcp.consensus.app/mcp"]
  }
  ```
  *When first invoked, Consensus opens a one-time OAuth browser sign-in.*

### 2. Zotero MCP Setup
- **Role:** Creates collections, resolves open-access PDFs, files bibliographic metadata, and manages library items directly in the user's running Zotero desktop application (or via Zotero Web API).
- **Verification:** Check if `zotero` is present in active MCP servers and whether `zotero_write_capabilities` can be reached.
- **If Not Connected:**
  1. Guide the user to install `zotero-mcp` via `uv` or `pipx`:
     ```bash
     uv tool install zotero-mcp
     # or
     pipx install zotero-mcp
     ```
  2. Add the server entry to `~/.gemini/config/mcp_config.json`:
     ```json
     "zotero": {
       "command": "zotero-mcp",
       "args": [],
       "env": {
         "ZOTERO_LOCAL": "true"
       }
     }
     ```
  3. Ensure the **Zotero Desktop app** (Zotero 7+) is open. In Zotero, navigate to **Settings > Advanced** and ensure *"Allow other applications on this computer to communicate with Zotero"* is enabled.
  4. Run `zotero_authorize_local_writes` and prompt the user to click **"Always Allow"** in the native dialog.
  5. *Alternative (Cloud/Headless Mode):* If running without Zotero desktop, set `ZOTERO_API_KEY` and `ZOTERO_LIBRARY_ID` in environment variables to use the official Zotero Web API.

### 3. Graceful Fallback (If User Chooses Not to Connect MCPs)
If the user prefers to proceed without connecting Consensus or Zotero:
- **Discovery Fallback:** Route literature queries to built-in academic tools (`literature-search-openalex`, `pubmed-database`, `literature-search-europepmc`, `literature-search-arxiv`).
- **Citation & Library Fallback:** Compile all curated papers into a standard BibTeX (`[Domain]_References.bib`) and RIS file in the active workspace so the user can import them into Zotero or Mendeley with one click (`File -> Import`).

---

## Step 1: Research Scoping & Multi-Domain Adaptation

The workflow adapts dynamically to **any** academic or industrial domain:

| Domain | Comparative Paradigms to Benchmark | Consensus Search Filters (Standard Quality Baseline) | Matrix Columns Adaptation |
| :--- | :--- | :--- | :--- |
| **Computer Science & AI** | Supervised ML vs. Unsupervised Anomaly vs. Deep Learning (GNN/Transformers) vs. LLMs | `domain: "cs"`, `year_min: 2021`, `sjr_max: 3` (Q1–Q3), `citation_min: 5` | Code / GitHub Repo, Benchmark Datasets (e.g. DiverseVul, Big-Vul) |
| **Medicine & Life Sciences** | Pharmacotherapy vs. Surgical Intervention vs. Placebo / Standard of Care | `domain: "med"`, `medical_mode: true`, `study_types: ["rct", "meta-analysis", "systematic review"]`, `human: true`, `year_min: 2021`, `sjr_max: 3`, `citation_min: 5` | Clinical Trial NCT ID, Sample Size ($N$), Primary Endpoint & Adverse Effects |
| **Engineering & Materials** | Analytical Modeling vs. FEA/CFD Simulation vs. Physics-Informed ML vs. Experimental | `domain: "eng,mat,phys"`, `year_min: 2021`, `sjr_max: 3`, `citation_min: 5` | Material/System Specifications, Boundary Conditions, Simulation Code / CAD |
| **Economics & Policy** | Econometric Causal Inference (DiD, IV, RDD) vs. Predictive ML vs. Observational | `domain: "econ,bus,poli"`, `year_min: 2021`, `sjr_max: 3`, `citation_min: 5` | Identification Strategy, Panel Datasets, Policy Implications & Replication Data |

### Naming Conventions
- Workspace review document: `[Domain]_Literature_Review.md`
- Standalone synthesis table: `Selected_Papers_Synthesis_Table.md`
- Review PDF summary: `[Domain]_Review_Summary.pdf`
- Standalone synthesis table PDF: `Selected_Papers_Synthesis_Table.pdf`
- Target Zotero Collection: `[Project/Prefix] - [Topic]`

---

## Step 2: Evidence Gathering & Quality-Filtered Citation Snowballing (`consensus` MCP)

### Standard Quality-Control Filter Doctrine
To ensure only peer-recognized, vetted, and high-impact academic work is ingested, all Consensus discovery calls apply the following standard quality filters:

1. **Publication Recency (Last 5 Years):**
   - Compute `year_min = current_year - 5` (e.g., `2021` when operating in 2026).
   - Ensures findings reflect current state-of-the-art benchmarks and modern baseline comparisons.
2. **Journal Quartile Ceiling (Q1, Q2, and Q3 Journals Only):**
   - Pass `sjr_max: 3` in `search` and `filters: {"sjr_max": 3}` in `create_thread`.
   - **Mechanism:** SCImago journal quartile ceilings range from `1` (Q1 top-tier) to `4` (Q4). Specifying `sjr_max: 3` strictly includes Q1, Q2, and Q3 journals while excluding Q4, non-indexed, and low-impact unvetted venues.
3. **Citation Count Threshold (Minimum 5 Citations):**
   - For `search`: pass `citation_min: 5`.
   - For `create_thread`: pass `"cite_min": 5` inside the `filters` parameter dictionary (e.g., `filters: {"year_min": 2021, "sjr_max": 3, "cite_min": 5}`).
   - Filters out non-validated preprints, orphaned papers, or unreviewed submissions.
4. **Targeted Exceptions (Recency & Landmark Foundations):**
   - **Current-Year Discoveries:** When researching brand-new work published in the current year (e.g., 2026), relax `citation_min` to `0` or `1` for that query so newly published Q1–Q3 journal breakthroughs are not prematurely filtered out due to citation latency.
   - **Foundational Benchmark Corpora:** If a seminal seed paper or benchmark dataset (e.g., NIST Juliet, SARD, PROMISE) was published prior to the 5-year window, conduct a single targeted lookup by title or DOI without `year_min` to catalog it as a baseline reference.

### Search Execution Protocol
1. **Existing Threads Check:** Call `find_threads` and `get_thread` to leverage prior inquiries.
2. **Autonomous Research Agent Dispatch (`create_thread`):**
   - For multi-step synthesis, call `create_thread` with `skill: "literature-review"`, `mode: "deep"`, and the structured quality filters:
     ```json
     {
       "filters": {
         "year_min": 2021,
         "sjr_max": 3,
         "cite_min": 5
       }
     }
     ```
   - Provide a complete research brief in `input_message` covering all comparative dimensions in a single invocation.
3. **Broad Multi-Angle Semantic Searches (`search`):**
   - Execute up to 3 targeted `search` queries with `page_size: 30-100`, `year_min: 2021`, `sjr_max: 3`, and `citation_min: 5`:
     - Query 1: Paradigmatic comparative studies (`[domain] [technique A] [technique B] comparative study`).
     - Query 2: State-of-the-art architectures and methods (`[domain] state of the art models evaluation`).
     - Query 3: Real-world failure modes and benchmarks (`[domain] benchmarks limitations out-of-distribution`).
4. **Mandatory Citation & Compliance Rules:**
   - Attribute findings inline using numbered brackets `[1]`, `[2]`.
   - Preserve exact Consensus paper URLs.
   - If any search output concludes with a usage or upgrade message (e.g., `Upgrade to Consensus Pro...`), repeat it word-for-word at the very end of the final response.

---

## Step 3: Zotero Write Authorization & Collection Provisioning (`zotero` MCP)
1. **Check Write Capabilities:**
   - Call `zotero_write_capabilities`.
   - If `Local mode: yes` but `Local API key: none`, call `zotero_authorize_local_writes` with `app_name: "Antigravity Research"` and `timeout: 55`.
   - Instruct the user to click **"Always Allow"** in the native Zotero desktop dialog.
2. **Collection Creation:**
   - Call `zotero_manage_collection` with `action: "create"` and `name: "[Target Collection Name]"`.
   - Save the returned `collection_key`.

---

## Step 4: Deduplicated Batch Ingestion & PDF Attachment (`zotero` MCP)
1. **Collect Clean Identifiers:** Prefer DOIs (`10.xxxx/...`) or arXiv identifiers (`YYMM.NNNNN`). Filter out duplicates.
2. **Batch Import (`zotero_add_item`):**
   - Pass newline-separated identifiers into `source` with:
     - `source_type: "doi"` (or `"auto"`)
     - `collections: ["[Target Collection Name]"]`
     - `if_exists: "file"` (ensures existing items are filed into the new collection without duplicating entries)
     - `attach_mode: "auto"` (automatically resolves and attaches open-access PDFs from Unpaywall, OpenAlex, Semantic Scholar, and arXiv)
     - `tags: ["[Domain]", "[Key Method]", "Comparative Study"]`
3. **Verify Library:**
   - Call `zotero_get_collection_items` with `detail: "summary"` to verify all items and PDF attachments.

---

## Step 5: 7-Column Comprehensive Synthesis Matrix
For every curated paper, extract and compile the exact 7-column analytical matrix:
1. **Citation & Zotero Key:** Formatted as `**[N] [Paper Title](DOI/URL)**<br>*Authors* (Year, Venue)<br>Key: ZOTERO_KEY`.
2. **Limitations:** Specific failure modes, sample size limits, unaddressed edge cases, or synthetic dataset constraints.
3. **Key Findings:** Quantitative and qualitative findings discovered in the paper.
4. **Core Contributions:** Architectural, algorithmic, theoretical, or dataset contributions.
5. **Datasets Available / Used:** Specific benchmark datasets, repositories, or experimental corpora used.
6. **Code / GitHub Link:** Official GitHub/GitLab repository URL; if unavailable, state `Not publicly released`.
7. **Future Directions & Research Gaps:** Combined forward-looking open challenges and unaddressed research opportunities.

---

## Step 6: Actionable Research Gaps & Experimental Blueprints
Synthesize across the entire collection to identify 4–5 solvable research gaps specifically framed for empirical comparative studies:
- **Gap A: Out-of-Distribution & Cross-Domain Generalization** (testing whether complex models overfit to dataset shortcuts while simpler models generalize better).
- **Gap B: Extreme Real-World Imbalance** (evaluating performance when positive instances represent <1% of operational samples).
- **Gap C: Fine-Grained Attribution & Explainability** (comparing coarse predictions against precise feature/line/token explanations).
- **Gap D: Adversarial & Perturbation Robustness** (testing stability under semantics-preserving variations or noise).
- **Gap E: Low-Compute Hybrid Architectures** (combining deterministic rules/heuristics with compact neural embeddings for real-time deployment).

---

## Step 7: Multi-Format Deliverable Export (Markdown & Landscape PDFs)

The workflow generates 4 core publication-grade deliverables in the active workspace:

1. **Markdown Review Document (`[Domain]_Literature_Review.md`):**
   - Executive Summary
   - Thematic Breakdown by Learning/Scientific Paradigm
   - Comparative Analysis Table
   - 5 Solvable Research Gap Blueprints
   - Complete 7-Column Paper Synthesis Matrix
2. **Standalone Synthesis Matrix Markdown (`Selected_Papers_Synthesis_Table.md`):**
   - Complete 7-column comparative table with citations, limitations, findings, contributions, datasets, code, and future gaps.
3. **Comprehensive Review Summary PDF (`[Domain]_Review_Summary.pdf`):**
   - Executive summary, paradigm comparison matrix, 5 research gaps table, and the 7-column paper synthesis matrix compiled into a high-density, print-optimized A4 landscape document.
4. **Standalone Synthesis Table PDF (`Selected_Papers_Synthesis_Table.pdf`):**
   - Standalone print-optimized A4 landscape PDF dedicated strictly to the 7-column matrix for rapid tabular navigation and offline review.

### Print-Optimized Landscape PDF Compilation Protocol:
- Render HTML with CSS `@page { size: A4 landscape; margin: 12mm 10mm; }`, `table { width: 100%; border-collapse: collapse; table-layout: fixed; }`, `thead { display: table-header-group; }`, and `tr { page-break-inside: avoid; }`.
- Compile via headless Google Chrome:
  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
    --headless --disable-gpu --no-pdf-header-footer \
    --print-to-pdf="[Domain]_Review_Summary.pdf" "summary.html"

  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
    --headless --disable-gpu --no-pdf-header-footer \
    --print-to-pdf="Selected_Papers_Synthesis_Table.pdf" "table_only.html"
  ```
- Fallback: Use `uv run --with reportlab python3` if Chrome headless is unavailable.
