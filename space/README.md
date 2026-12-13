---
title: Research Paper Metadata Database
emoji: 📚
colorFrom: blue
colorTo: indigo
sdk: static
pinned: false
license: apache-2.0
---

# 📚 Research Paper Metadata Database

Research paper metadata serving GLMP, ATAP and CopernicusAI, updated daily. The Space page shows the current paper count, read live from the suite's status file, so no count is typed on this card.

**Working prototype:** [browsable papers table](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/papers-database-table.html)

## What it is

The Research Paper Metadata Database is the structured metadata repository (not a file archive) for research papers across the CopernicusAI suite. It is the data layer that the suite's engines and audio briefings draw on, and the foundation for visualizing and analyzing the structure of scientific research.

## What runs today

- **Paper records:** standard identifiers (DOI, arXiv ID), publication information and abstracts, stored as structured JSON
- **Categorization:** papers are grouped by discipline and by the engine they serve
- **Embeddings for semantic search:** papers are embedded with OpenAI text-embedding-3-small; the CopernicusAI Space shows how many are embedded
- **Access:** browsing and search through the working prototype above and through the CopernicusAI public read API (endpoints listed on the [CopernicusAI Space](https://huggingface.co/spaces/garywelz/copernicusai))

## Planned, not built

These appear in the design but are not claimed as running:

- Citation networks and cross-references between papers
- Paradigm-shift indicators and quality scores stored per paper
- Entity extraction (genes, proteins, chemical compounds, equations) across the full corpus
- Links between papers and the Science Video Database

## Current limitations

- **Thin source coverage:** the scouts that run are PubMed and bioRxiv/medRxiv. arXiv acquisition is currently failing (the arXiv API is rate-limiting requests) and a replacement through arXiv's OAI-PMH interface is planned. NASA ADS has contributed no papers. The corpus is therefore weighted toward biology.
- **Language:** English-language papers only.
- **Update cycle:** records arrive on scheduled scout and ingest cycles, not in real time.

## 🎯 Position Within CopernicusAI Knowledge Engine

The database is a core data infrastructure component of the CopernicusAI Knowledge Engine:

- Source papers for CopernicusAI audio briefings, which are generated only after at least three source papers are confirmed
- Source references for the GLMP and ATAP engines
- The paper corpus behind the Research Tools Dashboard, a prototype first deployed in December 2025
- Supporting data for the Programming Framework's process collections

## 🔗 Related Projects

- [CopernicusAI](https://huggingface.co/spaces/garywelz/copernicusai) - Main knowledge engine integrating metadata with AI audio briefings
- [GLMP](https://huggingface.co/spaces/garywelz/glmp) - Genome Logic Modeling Project using metadata for source references
- [Programming Framework](https://huggingface.co/spaces/garywelz/programming_framework) - Process analysis method that can draw on the metadata
- [Science Video Database](https://huggingface.co/spaces/garywelz/sciencevideodb) - Video catalog; linking to papers is planned

## 💻 Technology Stack

- **Database:** Firestore (NoSQL) for flexible JSON storage
- **Storage:** Google Cloud Storage for associated assets
- **Embeddings:** OpenAI text-embedding-3-small
- **API:** the CopernicusAI public read API on Google Cloud Run

## 🔗 Resources

- **GitHub Repository:** [garywelz/metadata-database](https://github.com/garywelz/metadata-database)
- **Hugging Face Space:** [garywelz/metadata_database](https://huggingface.co/spaces/garywelz/metadata_database)

### How to Cite This Work

Welz, G. (2024–2025). *Research Paper Metadata Database*.
Hugging Face Spaces. https://huggingface.co/spaces/garywelz/metadata_database

---

**Part of the CopernicusAI Knowledge Engine**

© 2025–2026 Gary Welz. Licensed under the Apache License 2.0.

