# Legal Interoperability as Infrastructure: Computable Licensing in Biomedical Knowledge Graphs

## Overview

Biomedical knowledge graphs integrate dozens of heterogeneous data sources to support machine reasoning, data integration, and AI. While FAIR principles emphasize reusability and interoperability, **legal constraints function as hidden system dependencies** — license incompatibilities, non-commercial clauses, ShareAlike propagation, and bespoke terms of use determine what data can be programmatically combined, redistributed, or used in downstream applications.

This repository contains the **systematic licensing audit** of 39 biomedical data sources integrated into the [NCATS Biomedical Data Translator](https://ncats.nih.gov/translator) — a federated knowledge graph collection used for biomedical reasoning. It treats **legal interoperability as a first-class dimension of FAIR**.

---

## What's in This Repo

| File | Description |
|------|-------------|
| `Source Terms of Use Assessments.xlsx` | Per-source audit of license type, terms of use, commercial and redistribution permissions, attribution requirements, ShareAlike obligations, and component-level heterogeneity. Each of the 39 sources is classified into one of five operational reuse categories. |
| `1. Legal Interoperability - Talk Abstract - BOSC.pdf` | Accepted talk abstract for BOSC (Bioinformatics Open Source Conference) @ ISMB 2026. Also available as `.docx`. |
| `2. Legal Interoperability - Talk Slides - BOSC.pdf` | Presentation slides delivered at BOSC @ ISMB 2026. |

---

## Presentation

This work was presented as a talk at the **Bioinformatics Open Source Conference (BOSC) @ ISMB 2026**:

> Sundar S, Korn D, Carbon S, Su A, Brush M, Haendel M. *Legal interoperability as infrastructure: Enabling computable licensing in biomedical knowledge graphs.* BOSC @ ISMB 2026.

Both the presented materials are included in this repository:

- 📄 **Abstract** — [`1. Legal Interoperability - Talk Abstract - BOSC.pdf`](./1.%20Legal%20Interoperability%20-%20Talk%20Abstract%20-%20BOSC.pdf)
- 📊 **Slides** — [`2. Legal Interoperability - Talk Slides - BOSC.pdf`](./2.%20Legal%20Interoperability%20-%20Talk%20Slides%20-%20BOSC.pdf)

---

## Methodology

For each of the 39 Translator data sources, we extracted and assessed:

- Stated license and terms-of-use documentation
- Commercial use permissions
- Redistribution and derivative rights
- Attribution requirements
- ShareAlike / copyleft obligations
- Component-level licensing heterogeneity (e.g., mixed licenses within a single resource)

Each source was classified into one of **five operational reuse categories**:

| Category | Count | Examples |
|----------|-------|---------|
| **Public Domain / CC0** — No restrictions | 7 | Reactome, NCBI Gene, PubChem, ClinGen, ClinicalTrials |
| **CC BY** — Open with attribution required | 12 | UniProt, Orphanet, GO-CAM, IntAct, Alliance |
| **ShareAlike / Copyleft** — Derivatives must carry same license ("viral") | 6 | ChEMBL, BindingDB, GtoPdb, SIDER, DrugCentral, PharmGKB |
| **Restricted / NC / Purpose-Limited** — Non-commercial or proprietary | 12 | OMIM, DrugBank, KEGG, CTD, DisGeNET, HPO annotations |
| **Ambiguous** — No explicit license or unmaintained | 2 | TTD, STITCH |

---

## Key Findings

- **Fewer than half** of sources (19/39) carry permissive licenses (CC0 or CC BY)
- **ShareAlike propagation** across merged graphs can effectively relicense downstream outputs
- **Mixed licensing within single resources** (e.g., DisGeNET's dual CC BY / proprietary terms) requires record-level provenance tracking
- **Portal-level licenses can diverge from dataset-level restrictions** (e.g., LINCS)
- **Access does not equal reuse** — OMIM's API is publicly accessible but redistribution is restricted
- Missing or outdated licenses remain **restrictive by default**

Translator is open source — but its underlying data spans multiple incompatible license types, creating a paradox where outputs may not be openly shareable.

---

## Relevance

This audit framework and per-source classification are designed to be **reusable** by similar efforts: the Monarch Initiative, KG Hub, and comparable biomedical integration projects.

Next steps include a **machine-readable Legal-FAIR schema** and publication to [reusabledata.org](https://reusabledata.org/).

---

## Citation / Related Work

- Biomedical Data Translator Consortium. *Toward a universal biomedical data translator.* Clin Transl Sci. 2019.
- Wilkinson et al. *The FAIR Guiding Principles for scientific data management and stewardship.* Sci Data. 2016.
- Carbon et al. *An analysis and metric of reusable data licensing practices for biomedical resources.* PLoS One. 2019.

## Authors and Affiliations
[Shilpa Sundar, PharmD, MPS](https://www.linkedin.com/in/drshilpasundar/) - TISLab, Department of Genetics, UNC Chapel Hill

---

## License

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

The contents of this repository — the licensing audit spreadsheet, the documentation, and the presentation materials — are licensed under a
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](./LICENSE) for the full legal code.

You are free to **share** (copy and redistribute in any medium or format) and **adapt** (remix, transform, and build upon) this material for any purpose, including commercially, provided you give appropriate credit, link to the license, and indicate if changes were made.

**Suggested attribution:**

> Sundar S, Korn D, Carbon S, Su A, Brush M, Haendel M. *Licensing and Terms of Use Assessment of NCATS Biomedical Data Translator Sources.* 2026. https://github.com/Shilpasundar14/Licensing-and-Terms-of-Use-Assessment — licensed under CC BY 4.0.

CC BY 4.0 was chosen deliberately: this repository is data and documentation rather than software, and the audit argues that reusable resources should carry explicit, machine-readable, attribution-based terms. Applying that standard to this repository itself is the point. Any code added here later should be released separately under a software license (e.g., MIT or Apache-2.0), since Creative Commons licenses are not intended for source code.

**Note on assessed sources:** the licenses recorded in this audit belong to their respective data providers and are unchanged by this license. CC BY 4.0 covers this repository's own analysis, classification, and documentation only.
