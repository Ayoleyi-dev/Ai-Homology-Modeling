# Shigella dysenteriae ipaH Protein: Homology Modeling & Molecular Docking

## Overview
This in silico study evaluates the binding affinity and pharmacokinetic profiles of an 88-compound High-Throughput Virtual Screening (HTVS) library against the clinical standard antibiotic, Ciprofloxacin. The target is the ipaH virulence factor of *Shigella dysenteriae*, a critical gene for host cell invasion.

## Methodology
* **Target Identification:** NCBI BLASTn homology search yielding an E-value of 0.0.
* **3D Structure Prediction:** Generated via the ESMFold Generative AI API (average pLDDT score of 89.95/100).
* **Molecular Docking:** Executed using AutoDock Vina via PyRx within a constrained 25 Å³ site-specific grid box.
* **ADME-Tox Profiling:** Evaluated using SwissADME and ProTox 3.0.

## Key Findings
* **Thermodynamic Superiority:** The complex polycyclic alkaloid Sanguinarine achieved a binding affinity of -8.3 kcal/mol, significantly outperforming the Ciprofloxacin baseline of -6.6 kcal/mol.
* **Binding Interactions:** Sanguinarine establishes strong Pi-Alkyl interactions with active-site residues including ILE 129, LEU 120, LEU 107, LEU 124, and LEU 97[cite: 1].
* **Pharmacokinetics:** Both Sanguinarine and Coptisine passed Lipinski’s Rule of 5 with zero violations[cite: 1]. Sanguinarine demonstrated favorable oral safety (LD50: 778 mg/kg, Class 4) and an absence of hepatotoxicity.

## Structure-Activity Relationship (SAR)
Analysis across the 88-compound library demonstrated a strong negative correlation (r = -0.49) between molecular weight and binding affinity, indicating that larger, rigid scaffolds form more stable complexes within the ipaH active site.

## Repository Structure
Root
│   README.md
│
├───Code
├───Data
│   └───Structures
│           5154_ligand.pdbqt
│           Bioinformatics_Project_Ai_Homology_Modelling.ipynb
│           config.txt
│           Conformer3D_COMPOUND_CID_5154.sdf
│           Conformer3D_COMPOUND_CID_72322.sdf
│           coptisine.pdbqt
│           Coptisine_BestPose.pdbqt
│           dihydropiperlonguminine.pdbqt
│           Dihydro_BestPose.pdbqt
│           Sanguinarine_BestPose.pdbqt
│           shigella_protein_perfect.pdb
│           shigella_protein_perfect.pdbqt
│
├───DOCS
│       Manuscript - Homology Modeling and Molecular Docking Analysis of the Shigella dysenteriae ipaH Protein. Ayoleyi.docx
│
└───Results
    ├───Figures
    │       Figure_2_Sanguinarine_3D.png
    │       Figure_3_Sanguinarine_2D.png
    │
    └───Toxicity_reports
            ProTox-3.0 - Prediction of TOXicity of chemicals --  Coptisine.pdf
            ProTox-3.0 - Prediction of TOXicity of chemicals -- ciplofolxin.pdf
            ProTox-3.0 - Prediction of TOXicity of chemicals -- Sanguinarine.pdf