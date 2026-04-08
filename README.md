# Legal Interoperability as Infrastructure: Computable Licensing in Biomedical Knowledge Graphs

## Overview

Biomedical knowledge graphs integrate dozens of heterogeneous data sources to support machine reasoning, data integration, and AI. While FAIR principles emphasize reusability and interoperability, **legal constraints function as hidden system dependencies** — license incompatibilities, non-commercial clauses, ShareAlike propagation, and bespoke terms of use determine what data can be programmatically combined, redistributed, or used in downstream applications.

This repository contains the **systematic licensing audit** of 39 biomedical data sources integrated into the [NCATS Biomedical Data Translator](https://ncats.nih.gov/translator) — a federated knowledge graph collection used for biomedical reasoning. It treats **legal interoperability as a first-class dimension of FAIR**.

---

## What's in This Repo

| File | Description |
|------|-------------|
| `Source Terms of Use Assessments.xlsx` | Per-source audit of license type, terms of use, commercial and redistribution permissions, attribution requirements, ShareAlike obligations, and component-level heterogeneity. Each of the 39 sources is classified into one of five operational reuse categories. |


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
