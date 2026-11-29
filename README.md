# Open AGI Stack - SenseGraph

### The Query-to-Understanding Engine for Enterprise AI
*Bridging User Queries to Deep Understanding*

[![Deploy static content to Pages](https://github.com/openagistack-org/openagistack-sensegraph.github.io/actions/workflows/static.yml/badge.svg)](https://github.com/openagistack-org/openagistack-sensegraph.github.io/actions/workflows/static.yml)
[![Live Site](https://img.shields.io/badge/Live-SenseGraph-06b6d4?style=flat&logo=google-chrome)](https://sensegraph.openagistack.com/)

---

## 🔍 Overview

Natural human language is messy, casual, and ambiguous. **SenseGraph** translates unstructured user queries into grounded, deterministic knowledge graphs and scoped vector retrieval — ensuring autonomous agents act on exact concepts rather than guessing strings.

### The 6-Stage Query Understanding Pipeline

```text
User query
   │
   ▼
[1] Normalize ──► [2] Concept Resolution ──► [3] Confidence Policy
                                                   │
                     ┌─────────────────────────────┼───────────────────────┐
                     ▼                             ▼                       ▼
                auto-resolve                state assumption          ask the user
                     │                             │
                     └──────────────┬──────────────┘
                                    ▼
                          [4] Bounded Expansion (1–2 hops)
                                    ▼
                          [5] Scoped Retrieval (graph filters, vectors rank)
                                    ▼
                          [6] Context Packaging (facts + chunks + PROV-O)
                                    ▼
                             Grounded agent action
```

| Stage | Name | Character | Description |
|:-----:|:-----|:----------|:------------|
| **1** | **Normalize** | *String Ingestion* | Normalizes Unicode, standardizes case, fixes punctuation artifacts, and extracts linguistic lemmas. |
| **2** | **Concept Resolution** | *Concepts, Not Strings* | Resolves inputs into persistent, canonical URIs using exact labels, synonyms, fuzzy matching, and vector similarity. |
| **3** | **Confidence Policy** | *Tri-State Guardrails* | Evaluates certainty: auto-resolves high confidence (>0.85), states assumptions for medium (0.60–0.85), and prompts user disambiguation (<0.60). |
| **4** | **Bounded Expansion** | *Constrained Traversal* | Explores ontological relationships (`narrower`, `broader`, `related`) along whitelisted paths strictly capped at 1–2 hops. |
| **5** | **Scoped Retrieval** | *Graph Narrows, Vectors Rank* | Uses ontology boundaries to constrain candidate sets before vector and keyword engines rank the most relevant chunks. |
| **6** | **Context Packaging** | *Token-Budgeted Grounding* | Packages verbalized graph triples, verified text snippets, and PROV-O audit trails into token-budgeted prompt payloads. |
| **7** | **Continuous Feedback Backlog** | *Closed-Loop Learning* | Unmapped queries and execution hurdles feed back to domain curators as draft change proposals. |

---

## 🏛️ SenseGraph Design Principles

- **🎯 Concepts, Not Strings!**: Everything resolves to persistent URIs. No more ambiguity between 'ATM' (machine) and 'ATM' (asynchronous transfer mode).
- **⚡ Graph Narrows, Vectors Rank**: Ontological graphs define strict boundaries while vector search ranks the best matches within them.
- **🔒 Bounded & Explainable**: Predictable, shallow-hop traversals with explicit reasoning paths strictly capped at 1–2 hops eliminate runaway hallucinations.
- **👤 Humans Own the Vocabulary**: LLMs suggest synonyms and candidate mappings, but domain curators have final approve/deny control.
- **🔄 Close the Loop**: Failed query resolutions and unmapped phrases automatically queue up in the feedback backlog to expand future vocabulary.
- **📌 Traceable & Versioned**: Every fact retrieved carries its provenance receipt, timestamp, and active pinned ontology version.

---

## 🌐 Live Web Experience

This repository hosts the standalone interactive web application for **Open AGI Stack SenseGraph**, including:
- Interactive 6-stage pipeline reactive SVG visualization
- Deep-dive drilldown views for every stage with detailed service blocks
- Light / Dark adaptive theme switching with real-time SVG re-rendering
- Traditional Semantic Search vs SenseGraph comparison matrix
- Ready-to-use industry ontology starter packs (Enterprise, Healthcare, BFSI, Airlines, Life Sciences, Pharma, Hospital Systems)

---

### 👤 Author & Maintainer
Created by **[Dr. Amit Puri](https://go.amitpuri.com/home)** · Open AGI Stack
*Your Codes Reflect!*
