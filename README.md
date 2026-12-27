# codealpha_tasks
# Structural Prediction & Experimental Validation of SARS-CoV-2 Main Protease (Mpro) Using AlphaFold2

Template-free 3D structure prediction of the **SARS-CoV-2 Main Protease (Mpro)** monomer using **AlphaFold2 (`alphafold2_ptm`)** via ColabFold, validated against the experimental apo X-ray crystal structure (**PDB ID: `6Y2E`**) in **UCSF ChimeraX**.

![Global Superimposition of Predicted vs Experimental Mpro](figures/Fig02_Global_superimposition.webp)

---

## Project Objective
SARS-CoV-2 Mpro (306 residues, 33.8 kDa) is an essential viral protease that cleaves replicase polyproteins (`pp1a`/`pp1ab`) at ≥11 conserved sites and lacks closely related human homologues, making it a primary antiviral drug target (Jin et al., 2020; Gossen et al., 2021). This project evaluates whether **template-free AlphaFold2** can accurately reconstruct the global fold, functional domains, and catalytic site geometry of Mpro without PDB homology templates.

---

## Methods & Tools
* **Structure Prediction:** ColabFold v1.6.3 (`alphafold2_ptm`, 5 models, 3 recycles, `use_templates = false`, `num_relax = 0`, MMseqs2 MSA depth = 606 sequences).
* **Selected Model:** Rank-1 `model_3` (**mean pLDDT = 91.8**, **pTM = 0.852**, **80.7%** of residues ≥ 90 pLDDT, zero internal residues 10–300 below 70).
* **Experimental Validation:** Aligned against apo crystal structure **`6Y2E.pdb`** (Chain A; Zhang et al., 2020, as cited in Gossen et al., 2021) using **UCSF ChimeraX Matchmaker** (sequence alignment score = `1596.2`, 2.0 Å pruning cutoff).
* **Two-Tier RMSD Analysis:** Measured both **Global-Context Cα RMSD** (fixed full-protein alignment) and **Individual-Alignment Cα RMSD** (independent per-domain fit) alongside active-site catalytic dyad geometry.

---

## Quantitative Validation Summary (Rank-1 Model vs. `6Y2E`)

| Structural Region | Residue Span | Cα Pairs | Mean pLDDT | Global RMSD (Å) | Local RMSD (Å) | Local Fit Improvement |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Full Monomer (Pruned Core)** | Matchmaker core | 253 | — | **1.230** | — | — |
| **Full Monomer (All Residues)** | 1–306 | 306 | **91.74** | **1.813** | — | — |
| **Catalytic Core (Domains I + II)** | 8–184 | 177 | **94.04** | **1.545** | **0.896** | -42.0% |
| **Domain I (β-barrel)** | 8–101 | 94 | **95.20** | **1.340** | **0.956** | -28.7% |
| **Domain II (β-barrel)** | 102–184 | 83 | **92.74** | **1.748** | **0.601** | -65.6% |
| **Connecting Loop** | 185–200 | 16 | **90.15** | **0.866** | **0.348** | -59.8% |
| **Domain III (+ C-tail)** | 201–306 | 106 | **91.35** | **1.987** | **1.273** | -35.9% |
| **N-finger** | 1–7 | 7 | **43.10** | **4.680** | **2.436** | -47.9% |

* **Catalytic Dyad Geometry:** `His41 NE2 – Cys145 SG` = **3.612 Å** (pLDDT **96.81** and **96.38**); water-mediated catalytic network (`Arg40`, `His164`, `Thr175`, `Asp187`) predicted at **pLDDT 93.81–98.44**.

![Global vs Individual RMSD Comparison](figures/Fig05_RMSD_comparison_chart.png)

---

## Key Insights & Conclusions
1. **Sub-Angstrom Active-Site Fidelity:** Even completely template-free, AlphaFold2 reproduced the internal folds of Domain I (`0.956 Å`), Domain II (`0.601 Å`), the connecting loop (`0.348 Å`), and the combined catalytic core (`0.896 Å`) to sub-angstrom accuracy.
2. **Rigid-Body Tilt Over Misfolding (Confirmed by PAE):** The 29–66% RMSD drop upon local fitting reflects minor inter-domain orientation shifts rather than local misfolding—anticipated a priori by AlphaFold2's PAE matrix (`3.53 Å` Domain I↔II inter-PAE vs. `6.70 Å` Catalytic Core↔Domain III inter-PAE).
3. **Evolutionary Plasticity in MSA & Domain III:** Localized MSA coverage dips (~44–52 and ~244–275) map directly onto the flexible active-site loop **ASL1** and the evolutionarily variable **Domain III** (Jin et al., 2020; Gossen et al., 2021).
4. **Homodimer Biology Explains the N-Finger Outlier (`4.680 Å`):** In the native Mpro homodimer, `Ser1` of protomer B stabilizes protomer A's S1 pocket via H-bonds to `Phe140` and `Glu166` (Jin et al., 2020; Gossen et al., 2021). Modeling an isolated monomer removes this interface, and AlphaFold2 accurately flagged both unpartnered termini with low pLDDT (`< 50`) and high PAE (`16.75–20.27 Å` vs. core).
5. **Drug Discovery Caveat & Next Step:** Because apo structures like `6Y2E` show low virtual-screening enrichment (`EF < 5%`) due to ligand-induced pocket plasticity (Gossen et al., 2021), downstream virtual screening should combine **AlphaFold-Multimer homodimer modeling** with holo-state or ensemble docking.

---

## Visual Highlights

| Catalytic Pocket (`His41–Cys145 = 3.612 Å`) | 3D pLDDT Confidence Map |
| :---: | :---: |
| ![Catalytic Pocket](figures/Mpro_catalytic_pocket.webp) | ![pLDDT Confidence](figures/Fig04_plDDT_Confidence.webp) |

![Predicted Aligned Error Heatmaps](figures/mpro_monomer_f6ed5_pae.png)

---

## Repository Contents
* **`report/`** — Full technical validation report ([PDF](report/SARS-CoV-2_Mpro_AlphaFold2_Validation_Report.pdf) & [DOCX](report/SARS-CoV-2_Mpro_AlphaFold2_Validation_Report.docx)).
* **`structures/`** — Top-ranked predicted `.pdb` model and experimental `6Y2E.pdb`.
* **`colabfold_outputs/`** — Input sequence `.csv`, `config.json`, `log.txt`, `cite.bibtex`, and rank-1 pLDDT/PAE `.json` files.
* **`analysis/`** — Clean `rmsd_summary.csv` and `chimerax_commands.txt`.
* **`figures/`** — ChimeraX structural overlays, ColabFold diagnostic plots, and RMSD comparison chart.

---

## References
1. Jin, Z. *et al.* (2020). Structure of Mpro from SARS-CoV-2 and discovery of its inhibitors. *Nature*, 582(7811), 289–293. https://doi.org/10.1038/s41586-020-2223-y
2. Gossen, J. *et al.* (2021). A Blueprint for High Affinity SARS-CoV-2 Mpro Inhibitors from Activity-Based Compound Library Screening Guided by Analysis of Protein Dynamics. *ACS Pharmacology & Translational Science*. https://doi.org/10.1021/acsptsci.0c00215
3. Zhang, L. *et al.* (2020). Crystal structure of SARS-CoV-2 main protease provides a basis for design of improved α-ketoamide inhibitors [PDB ID: 6Y2E; as cited in Gossen et al., 2021]. *Science*, 368(6489), 409–412.
