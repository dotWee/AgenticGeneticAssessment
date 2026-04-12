# Genetic Variant Reference — Key rsIDs by Pathway

This file serves as a quick-reference knowledge base for the Geneticist and Clinician agents.
It lists the minimum required variants, their functional significance, and key interaction notes.

Evidence support: pair pathway interpretations with `knowledge/pubmed-evidence-lookup.md`
to seed high-quality PMIDs before running fresh PubMed searches.

## One-Carbon / Methylation

| Gene  | rsid      | Variant Name | Risk Allele | Functional Impact                            |
| ----- | --------- | ------------ | ----------- | -------------------------------------------- |
| MTHFR | rs1801133 | C677T        | T           | ~35% reduced per T allele (TT = ~70%)        |
| MTHFR | rs1801131 | A1298C       | C           | Moderate reduction, compounded with 677      |
| MTRR  | rs1801394 | A66G         | G           | Reduced methionine synthase reductase        |
| MTR   | rs1805087 | A2756G       | G           | Altered methionine synthase, B12 utilization |
| CBS   | rs234706  | C699T        | T           | Potentially upregulated CBS                  |

**Key interactions:** Compound MTHFR + MTRR + MTR effects. COMT slow + MTHFR impaired = methylfolate sensitivity.
**Confirm with:** Homocysteine, B12, folate, MMA.

## Neurotransmitters / Catecholamines

| Gene   | rsid      | Variant Name | Risk Allele | Functional Impact                         |
| ------ | --------- | ------------ | ----------- | ----------------------------------------- |
| COMT   | rs4680    | Val158Met    | A (Met)     | Slow COMT → higher catecholamines         |
| BDNF   | rs6265    | Val66Met     | T (Met)     | Reduced activity-dependent BDNF secretion |
| ADRA2A | rs1800544 | C-1291G      | C           | Altered noradrenergic signaling           |

**Key interactions:** COMT slow + stress load = higher anxiety/focus tradeoff. BDNF Met + exercise = amplified benefit.
**Confirm with:** Clinical assessment; self-reported stress/focus patterns.

## Lipids / Neurodegeneration

| Gene | rsid     | Variant Name   | Risk Allele | Functional Impact |
| ---- | -------- | -------------- | ----------- | ----------------- |
| APOE | rs429358 | E4 determinant | C           | E4 allele marker  |
| APOE | rs7412   | E2 determinant | T           | E2 allele marker  |

**Haplotype logic:**

- rs429358 TT + rs7412 CC = E3/E3 (common)
- rs429358 TC + rs7412 CC = E3/E4
- rs429358 CC + rs7412 CC = E4/E4
- rs429358 TT + rs7412 CT = E2/E3
- rs429358 TT + rs7412 TT = E2/E2

**Key interactions:** E4 + saturated fat = amplified LDL. E4 + high ApoB = aggressive intervention warranted.
**Confirm with:** ApoB, LDL-P, Lp(a), NMR lipoprofile, coronary calcium score.

## Longevity / Stress Response

| Gene  | rsid      | Variant Name | Risk Allele | Functional Impact                                 |
| ----- | --------- | ------------ | ----------- | ------------------------------------------------- |
| FOXO3 | rs2802292 | —            | G           | Associated with longevity in multiple populations |

## Inflammation / Immune

| Gene      | rsid      | Variant Name | Risk Allele | Functional Impact                      |
| --------- | --------- | ------------ | ----------- | -------------------------------------- |
| TNF-alpha | rs1800629 | G-308A       | A           | Increased TNF-alpha expression         |
| IL-6      | rs1800795 | G-174C       | C           | Higher IL-6 levels (context-dependent) |
| IL-10     | rs1800896 | G-1082A      | A           | Lower anti-inflammatory IL-10          |

**Confirm with:** hs-CRP, ESR, IL-6 (if available).

## BP / RAAS

| Gene  | rsid   | Variant Name | Risk Allele | Functional Impact                         |
| ----- | ------ | ------------ | ----------- | ----------------------------------------- |
| AGTR1 | rs5186 | A1166C       | C           | Enhanced angiotensin II, salt sensitivity |

## Weight / Appetite / Metabolism

| Gene  | rsid      | Variant Name | Risk Allele | Functional Impact                         |
| ----- | --------- | ------------ | ----------- | ----------------------------------------- |
| FTO   | rs9939609 | —            | A           | ~1–3 kg BMI increase per allele           |
| PPARG | rs1801282 | Pro12Ala     | G (Ala)     | Improved insulin sensitivity (protective) |
| ADRB2 | rs1042713 | Arg16Gly     | G (Gly)     | Altered beta-adrenergic receptor          |
| ADRB2 | rs1042714 | Gln27Glu     | G (Glu)     | Altered receptor sensitivity              |

## Lactose

| Gene     | rsid      | Variant Name | Risk Allele | Functional Impact                  |
| -------- | --------- | ------------ | ----------- | ---------------------------------- |
| LCT/MCM6 | rs4988235 | -13910 C>T   | C           | Lactase non-persistence (European) |
| LCT/MCM6 | rs182549  | -22018 G>A   | C           | Lactase non-persistence (European) |

## Caffeine

| Gene   | rsid     | Variant Name | Risk Allele | Functional Impact         |
| ------ | -------- | ------------ | ----------- | ------------------------- |
| CYP1A2 | rs762551 | \*1F         | C           | Slow caffeine metabolizer |

**Key interactions:** Slow metabolizer + >2 cups/day = increased CVD risk.

## Detox / Oxidative Stress

| Gene  | rsid      | Variant Name | Risk Allele | Functional Impact                    |
| ----- | --------- | ------------ | ----------- | ------------------------------------ |
| GSTP1 | rs1695    | Ile105Val    | G (Val)     | Altered glutathione conjugation      |
| NQO1  | rs1800566 | Pro187Ser    | T (Ser)     | Reduced detox enzyme activity        |
| SOD2  | rs4880    | Ala16Val     | T (Val)     | Altered SOD2 mitochondrial transport |

## Vitamin D Signaling

| Gene | rsid      | Variant Name | Risk Allele | Functional Impact                   |
| ---- | --------- | ------------ | ----------- | ----------------------------------- |
| VDR  | rs2228570 | FokI         | T           | Altered vitamin D receptor activity |
| VDR  | rs1544410 | BsmI         | A           | Modulates VDR expression            |
| VDR  | rs7975232 | ApaI         | A           | Modulates VDR expression            |
| VDR  | rs731236  | TaqI         | G           | Modulates VDR expression            |

**Confirm with:** 25-OH vitamin D, 1,25-dihydroxyvitamin D.

## Iron Overload

| Gene | rsid      | Variant Name | Risk Allele | Functional Impact                         |
| ---- | --------- | ------------ | ----------- | ----------------------------------------- |
| HFE  | rs1800562 | C282Y        | A           | Hemochromatosis risk (homozygous = high)  |
| HFE  | rs1799945 | H63D         | G           | Mild iron accumulation; compound het risk |

**Key interactions:** C282Y homozygous = clinical hemochromatosis. C282Y/H63D compound heterozygote = moderate risk.
**Confirm with:** Ferritin, serum iron, TIBC, transferrin saturation.

## Histamine

| Gene       | rsid       | Variant Name | Risk Allele | Functional Impact                     |
| ---------- | ---------- | ------------ | ----------- | ------------------------------------- |
| DAO (AOC1) | rs10156191 | —            | A           | Reduced diamine oxidase activity      |
| DAO (AOC1) | rs1049793  | —            | G           | Reduced diamine oxidase activity      |
| HNMT       | rs11558538 | Thr105Ile    | T           | Reduced histamine N-methyltransferase |

**Key interactions:** DAO + HNMT compound = high histamine intolerance risk.
**Confirm with:** DAO activity test, food/symptom diary.

## Celiac Risk

| Gene      | rsid      | Variant Name | Risk Allele | Functional Impact                           |
| --------- | --------- | ------------ | ----------- | ------------------------------------------- |
| HLA-DQ2.5 | rs2187668 | —            | T           | DQ2.5 haplotype (necessary, not sufficient) |
| HLA-DQ8   | rs7454108 | —            | C           | Proxy tag SNP, limited array resolution     |

**Note:** Array genotyping has limited HLA resolution. Absence of tag SNPs does NOT rule out celiac risk.
**Confirm with:** tTG-IgA, DGP, total IgA.

## Microbiome / Secretor

| Gene | rsid     | Variant Name | Risk Allele | Functional Impact                          |
| ---- | -------- | ------------ | ----------- | ------------------------------------------ |
| FUT2 | rs601338 | G428A        | A           | Non-secretor = altered gut microbiome, B12 |

## Circadian

| Gene  | rsid      | Variant Name | Risk Allele | Functional Impact           |
| ----- | --------- | ------------ | ----------- | --------------------------- |
| CLOCK | rs1801260 | 3111 T>C     | C           | Evening chronotype tendency |

**Key interactions:** CLOCK variant + irregular schedule = amplified circadian disruption.
