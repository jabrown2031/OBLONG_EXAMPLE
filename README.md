# OBLONG_EXAMPLE
# Reversible Near-Infrared Vision: Computational & Pharmacological Research Roadmap

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/github/1511639345.svg)](https://doi.org/10.5281/zenodo.25641900)

An open-science research proposal and technical roadmap for extending functional human visual sensitivity into the **700–850 nm edge-near-infrared (NIR) spectrum** without permanent genetic modification, invasive intraocular injections, or restrictive Vitamin A1 starvation diets.

**Interactive Whitepaper & Diagrams:** Open [`nir-vision-roadmap.html`](./nir-vision-roadmap.html) in any browser (or view via GitHub Pages).

---

## Core Concept

Freshwater fish and amphibians naturally shift their vision into the near-infrared by expressing the cytochrome P450 enzyme **CYP27C1** in the retinal pigment epithelium (RPE), converting dietary Vitamin A1 (retinol) into **Vitamin A2 (3,4-didehydroretinal)**. Humans retain an intact *CYP27C1* gene on chromosome 2, but keep it epigenetically silent in the eye.

This roadmap combines **multi-scale *in silico* discovery** with a **two-stage topical ophthalmic protocol**:

1. **Multi-Scale Computational Screening:**
   * **CellGemma:** Virtual single-cell perturbation screening to identify non-toxic small molecules that selectively derepress *CYP27C1* in human RPE cells.
   * **AlphaFold Kinome:** Kinase signaling network mapping to replace systemic thyroid hormone ($T_3$) triggers with selective phosphorylation switches governing chromatin opening and mitochondrial retinol transport.
   * **AlphaFold 3:** Structural modeling of the *CYP27C1*–adrenodoxin electron-transfer complex to design allosteric catalytic boosters and reversible heme-site inhibitors.
2. **Stage 1 — "Progress" Eye Drop (Induction & Maintenance):**
   * Delivers a *CYP27C1* derepressor, an allosteric adrenodoxin booster, and a localized RBP4/STRA6 dietary shield via mucoadhesive trans-scleral nanomicelles.
   * Shifts L-cone peak sensitivity from ~560 nm to ~628 nm over a 7–10 day loading window, bringing 850 nm active illuminators, beacons, and twilight $\text{OH}$ airglow into naked-eye visibility.
3. **Stage 2 — "Flush" Eye Drop (Rapid Reversal):**
   * Pairs a reversible *CYP27C1* heme-site inhibitor with high-concentration Vitamin A1 (retinyl palmitate/retinol) and 15–20 minutes of controlled daylight photobleaching to swap bound A2 chromophores back to A1 within **48–72 hours**.

---

## Repository Structure

```text
├── index.html                # GitHub Pages root redirect to nir-vision-roadmap.html
├── nir-vision-roadmap.html   # Standalone publication whitepaper with inline SVG diagrams
├── CITATION.cff              # Machine-readable citation metadata for GitHub & Zenodo
├── LICENSE                   # Creative Commons Attribution 4.0 International (CC BY 4.0)
└── README.md                 # Project overview, architecture summary, and citation guide
```

---

## Validation Roadmap Summary

| Phase | Timeline | Focus Area | Key Deliverable |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Months 1–4 | *In Silico* Target & Ligand Discovery | Ranked small-molecule derepressors, kinase switches, and P450 modulators |
| **Phase 2** | Months 5–9 | *In Vitro* Human iPSC-RPE Assays | qPCR *CYP27C1* induction & LC-MS/MS A1-to-A2 conversion metrics |
| **Phase 3** | Months 10–14 | *Ex Vivo* Trans-Scleral PK/PD | Mucoadhesive nanomicelle scleral permeability and choroid/RPE dosing |
| **Phase 4** | Months 15–21 | Preclinical *In Vivo* ERG & Clearance | 650–850 nm electroretinography & 48–72 hr photobleaching Flush validation |
| **Phase 5** | Months 22–30 | Monocular Optical Calibration | Longitudinal chromatic aberration (~1.0–1.5 D) correction & Phase I safety |

---

## How to Cite

If you build upon this conceptual framework, ophthalmic dosing architecture, or computational screening pipeline, please cite this repository:

```bibtex
@misc{nir_vision_roadmap_2026,
  author       = {jabrown2031},
  title        = {Reversible Near-Infrared Vision: A Computational \& Pharmacological Research Roadmap},
  year         = {2026},
  month        = dec,
  version      = {1.0.0},
  publisher    = {GitHub / Zenodo},
  doi          = {10.5281/zenodo.25641900},
  url          = {https://github.com/jabrown2031/OBLONG_EXAMPLE}
}
```

---

## Disclaimer

*This repository presents a theoretical computational and pharmacological research roadmap for scientific discussion and preclinical investigation only. None of the proposed formulations are approved for human use.*

