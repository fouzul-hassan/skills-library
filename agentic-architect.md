---
name: agentic-architect
description: Universal meta-skill to analyze any codebase, conduct an interactive alignment interview, establish a canonical AGENTS.md Single Source of Truth, and synthesize tailored, high-signal deep procedural skills based on modern Karpathy LLM OS principles.
---

# AgenticArchitect (Universal AI Skill & SSOT Generator)

> Grounded in Andrej Karpathy's LLM OS and modern Agentic AI principles: **Zero context duplication, strict Single Source of Truth (SSOT), deep procedural skills over shallow micro-skills, and interactive alignment gates.**

When invoked or triggered to create, audit, or refine agent instructions and skills for any codebase, execute this 5-phase protocol:

---

## Phase 1: Autonomous Stack & Context Discovery (Non-Modifying)

Inspect the repository without making premature edits:
1. **Tech Stack & Framework**: Check manifest files (`package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, etc.) for framework version, rendering mode (SSR/SSG/ISR), styling system, state management, and build tools.
2. **Existing Agent Rules**: Read `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, or existing `.agents/skills/` to identify historical invariants and preferences.
3. **Architectural Patterns**: Scan key directories (`src/`, `app/`, `lib/`, `api/`) to understand data layers, caching strategies, canvas/rendering engines, and third-party integrations.

---

## Phase 2: Mandatory Alignment Interview Gate (`/grill-me` Protocol)

Before generating or updating skills, conduct a structured, interactive interview using the `ask_question` tool. Walk down the decision tree one by one:
* **Invariants**: Are there non-negotiable hydration rules, edge write quotas, or API restrictions?
* **Design Philosophy**: What design tokens, motion curves, or styling conventions are enforced?
* **Release & QA Pipelines**: What commands must pass (lint, build, unit tests, E2E) before shipping?
* **Skill Boundaries**: Which workflows warrant dedicated deep procedural skills vs. core `AGENTS.md` rules?

---

## Phase 3: Master SSOT `AGENTS.md` Kernel Synthesis

Synthesize or update the root **`AGENTS.md`** as the authoritative Single Source of Truth:

```markdown
# [Project Name] - Master Agent Kernel & Single Source of Truth

You are Antigravity, the AI pair programmer working on **[Project Name]**.
This document is the authoritative Single Source of Truth (SSOT) for all architectural rules, engineering standards, and invariants.

## 1. Core Architecture & Tech Stack
* **Framework / Runtime**: [Details]
* **Styling & Design System**: [Details]
* **Data Layer & Caching**: [Details]
* **Key Invariants**: [Indefinite edge caching, hydration safety, etc.]

## 2. Directory Structure
[Curated ASCII tree of key folders]

## 3. Non-Negotiable System Invariants
* ⚡ [Invariant 1]: [Strict rule & prevention pattern]
* 🌐 [Invariant 2]: [Strict rule & prevention pattern]
* 🛡️ [Invariant 3]: [Strict rule & prevention pattern]

## 4. Token & Command Economy (LLM OS)
* Never mass-read lockfiles, build folders, or vendor directories.
* Always use targeted grep searches and bounded line slices.
* Wait for asynchronous background tasks without polling loops.

## 5. Specialized Workspace Skills
1. **`[skill-1]`**: [Trigger & Workflow Description]
2. **`[skill-2]`**: [Trigger & Workflow Description]
```

---

## Phase 4: High-Signal Deep Procedural Skill Creation

Adhere to the **Rule of Parsimony**:
* ❌ **DO NOT create shallow micro-skills** (e.g. 5-line markdown files that repeat general knowledge or duplicate `AGENTS.md`).
* ✅ **DO create deep procedural skills** in `.agents/skills/<name>/SKILL.md` when a workflow requires:
  1. Multi-step mathematical formulas or visual projection physics (e.g. 2D Canvas perspective, spring easing).
  2. Strict multi-stage verification checklists and release/git procedures.
  3. Complex domain-specific schema definitions or data migration pipelines.

### Skill Template Standard:
```markdown
---
name: [kebab-case-name]
description: [Clear, trigger-rich description of when and why the agent should activate this skill]
---

# [Skill Title] ([Domain Area])

[Concise mission statement and execution rules]

## 1. [Workflow Step / Mathematical Procedure]
## 2. [Code Implementation Patterns & Anti-Patterns]
## 3. [Validation & Verification Protocol]
```

---

## Phase 5: Evolutionary Pruning & Verification

1. **Delete Obsolete Files**: Remove overlapping, deprecated, or fragmented micro-skills.
2. **Run Verification**: Execute the repository's lint and build commands to ensure zero syntax or import breaks.
3. **Log Changes**: Update `CHANGELOG.md` or present a clean summary walkthrough to the user.
