# Molecular Docking Pipeline with AutoDock Vina 1.1.2

**English** | [Português](README.pt-BR.md)

A cloud-based molecular docking pipeline that runs entirely in Google Colab, designed for teaching computational chemistry and computer-aided drug design without local software installation or high-performance hardware.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jonegreiro/AutoDock_Vina_v_1.1.2./blob/main/Pipeline_AutoDock_Vina_1_1_2_EN.ipynb)
**English notebook:** `Pipeline_AutoDock_Vina_1_1_2_EN.ipynb`

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jonegreiro/AutoDock_Vina_v_1.1.2./blob/main/Pipeline_do_Autodock_Vina_1_1_2.ipynb)
**Portuguese notebook:** `Pipeline_do_Autodock_Vina_1_1_2.ipynb`

## What the pipeline does

Starting from a protein structure in the Protein Data Bank (PDB), the notebook guides the user through the complete docking workflow:

1. **Target preparation** – download the PDB structure, visualize it interactively (py3Dmol), remove non-protein residues and extract individual receptor chains.
2. **Receptor parameterization** – add polar hydrogens and assign charges at a chosen pH with PDB2PQR, then generate the receptor PDBQT file with MGLTools (Gasteiger charges).
3. **Co-crystallized ligand extraction** – extract the reference ligand and convert it to PDBQT at a defined pH with Open Babel.
4. **Search-space definition** – generate the AutoDock Vina configuration file (`conf.txt`) centered on the co-crystallized ligand coordinates, with user-defined exhaustiveness and number of modes.
5. **Redocking validation** – redock the co-crystallized ligand with AutoDock Vina 1.1.2, extract the predicted poses, and calculate the RMSD against the crystallographic pose (values below 2.0 Å indicate a validated protocol).
6. **Ligand preparation from SMILES** – convert student- or user-designed SMILES strings to 3D structures (Open Babel, GAFF minimization) and then to PDBQT at the working pH.
7. **Docking** – run AutoDock Vina for the prepared ligands and save all inputs, poses, and log files, optionally archiving the results to Google Drive.

## Requirements

- A Google account to run the notebook in Google Colab (free tier is sufficient).
- No local installation: Biopython, py3Dmol, PDB2PQR, RDKit, Open Babel, MGLTools, and AutoDock Vina 1.1.2 are installed automatically inside the Colab runtime.
- A PDB ID for the target of interest (e.g., a cyclooxygenase structure co-crystallized with a known inhibitor), or your own receptor/ligand files.

## Repository contents

| File | Description |
| --- | --- |
| `Pipeline_AutoDock_Vina_1_1_2_EN.ipynb` | English version of the Colab pipeline |
| `Pipeline_do_Autodock_Vina_1_1_2.ipynb` | Portuguese version of the Colab pipeline |
| `Atividade 1 (PDB).pdf` | Guided activity 1 – exploring the Protein Data Bank (Portuguese) |
| `Atividade 2 - Pipeline de docking molecular.pdf` | Guided activity 2 – the molecular docking pipeline (Portuguese) |
| `Atividade 3 - Manipulando a ferramenta de desenho de estruturas químicas.pdf` | Guided activity 3 – chemical structure drawing tools (Portuguese) |
| `Atividade 4 - Explorando o servidor da web SwissADME^.pdf` | Guided activity 4 – the SwissADME web server (Portuguese) |
| `Docking_*.rar` | Example docking outputs for COX targets (1EQG, 1PXX, 3KK6, 5F1A, 5IKR) |

## Educational use

This pipeline was developed for the Theoretical Organic Chemistry II course in the undergraduate Pharmacy program at the Federal University of Ceará (UFC), Brazil, as part of a course-based undergraduate research experience (CURE). Students selected a known nonsteroidal anti-inflammatory drug (NSAID) co-crystallized with COX-1 or COX-2, proposed structural derivatives based on organic reactions from the course, and evaluated predicted binding affinities, intermolecular interactions, and drug-likeness profiles.

## Citation

If you use this pipeline in teaching or research, please cite the archived release:

> Negreiro, J. M. *Molecular Docking Pipeline with AutoDock Vina 1.1.2* (Version 1.0.0) [Computer software]. Zenodo.

## License

This project is released under the MIT License – see the [LICENSE](LICENSE) file for details. Third-party tools installed by the notebook (AutoDock Vina, MGLTools, Open Babel, PDB2PQR, RDKit, Biopython, py3Dmol) remain under their own licenses.

## Support

Questions or bug reports: please open an issue in this repository.
