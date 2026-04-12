# PubMed Evidence Lookup Tables

Purpose: fast, repeatable citation anchors for Geneticist, Clinician, and Reviewer.
Use these as default evidence seeds, then run fresh PubMed searches for user-specific edge cases.

Evidence tiers in this file:

- Foundational: older but highly cited/consensus-forming work
- Current: recent guideline, large cohort, or meta-analysis

## Core Genetic Findings Table

| Pathway                  | Gene/Topic                                                | Evidence Use                                                             |     PMID | Year | Study Type                                    | Tier         |
| ------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------ | -------: | ---: | --------------------------------------------- | ------------ |
| Lipids/Neurodegeneration | APOE and late-onset AD risk                               | Anchor for APOE4 risk framing and mechanism language                     | 31367008 | 2019 | Narrative review (Nat Rev Neurol)             | Foundational |
| Lipids/Neurodegeneration | AD GWAS including APOE locus                              | Supports "well-replicated" language for AD genetic architecture          | 24162737 | 2013 | Large GWAS meta-analysis (74,046 individuals) | Foundational |
| Lipids/Cardiometabolic   | APOE x dietary fat response                               | Supports conditional language for genotype-modulated lipid response      | 23134888 | 2012 | Human intervention study                      | Foundational |
| Lipids/Cardiometabolic   | LDL change after replacing SFA with unsaturated fat       | Supports dietary fat-first strategy in APOE/LDL pathways                 | 39111551 | 2024 | Sequential dietary intervention (RISSCI-1)    | Current      |
| Methylation/One-carbon   | MTHFR C677T and CHD (bias-reduced meta-analysis)          | Supports cautious CVD interpretation and homocysteine-first confirmation | 22363213 | 2012 | Meta-analysis                                 | Foundational |
| Methylation/One-carbon   | MTHFR genotype impact during folic acid interventions     | Supports genotype-aware folate response language                         | 26497154 | 2017 | Meta-analysis of intervention studies         | Foundational |
| Weight/Metabolism        | FTO rs9939609 and metabolic syndrome (Chinese population) | Supports FTO adiposity/metabolic risk signal with population caveat      | 32303904 | 2020 | Meta-analysis                                 | Current      |
| Weight/Metabolism        | FTO SNPs and obesity risk (Korean adults)                 | Supports replication language for FTO obesity association                | 36777800 | 2023 | Meta-analysis from nationwide data            | Current      |
| Caffeine/Cardiovascular  | CYP1A2 genotype, coffee, MI risk                          | Core evidence for slow-metabolizer caution framing                       | 16522833 | 2006 | Case-control study (JAMA)                     | Foundational |
| Caffeine/Cardiovascular  | Caffeine-metabolism genetics and CVD risk                 | Supports modern, prospective framing beyond single study                 | 30838377 | 2019 | Prospective cohort genetics analysis          | Current      |
| Iron Overload            | EASL guideline for haemochromatosis                       | Primary guideline anchor for HFE interpretation and lab workflow         | 35662478 | 2022 | Clinical practice guideline                   | Current      |
| Iron Overload            | ACG hereditary hemochromatosis guideline                  | Secondary guideline anchor for US-oriented recommendations               | 31335359 | 2019 | Clinical guideline                            | Current      |
| Celiac/GI                | AGA celiac diagnosis/monitoring update                    | Supports HLA as rule-out support, serology-first diagnosis logic         | 30578783 | 2019 | Expert clinical practice update               | Current      |
| Celiac/GI                | ACG celiac guideline                                      | Reinforces DQ2/DQ8 as necessary-not-sufficient framing                   | 23609613 | 2013 | Clinical guideline                            | Foundational |

## Optional Supporting Table (Lower Priority / Contextual)

| Pathway             | Gene/Topic                                                  | Evidence Use                                                            |     PMID | Year | Study Type                        |
| ------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------- | -------: | ---: | --------------------------------- |
| Vitamin D signaling | VDR polymorphisms and metabolic/inflammatory markers in T2D | Context only; avoid overgeneralizing across outcomes                    | 40292491 | 2026 | Systematic review + meta-analysis |
| Neuroplasticity     | BDNF rs6265 x physical activity on cognition                | Context for exercise-response personalization, not deterministic claims | 40547329 | 2025 | Observational aging cohort        |

## Agent Query Templates

Use these exact patterns when you need updated citations:

- APOE:
    - "APOE genotype LDL response dietary saturated fat intervention"
    - "APOE4 Alzheimer risk review"
- MTHFR:
    - "MTHFR C677T homocysteine folate intervention meta-analysis"
- FTO:
    - "FTO rs9939609 obesity meta-analysis adults"
- CYP1A2:
    - "coffee CYP1A2 genotype myocardial infarction"
    - "caffeine metabolism genetics cardiovascular risk cohort"
- HFE:
    - "hereditary hemochromatosis guideline"
- Celiac:
    - "celiac diagnosis guideline HLA DQ2 DQ8"

## Usage Rules

1. Start with this table for baseline citations in High/Medium claims.
2. Add at least 1 recent paper (<=5 years when available) per high-impact pathway.
3. Downgrade evidence when only small or inconsistent studies are found.
4. Keep language conditional: "associated with" and "if phenotype/labs confirm".
5. Never use these papers to justify treatment without phenotype and lab confirmation.
