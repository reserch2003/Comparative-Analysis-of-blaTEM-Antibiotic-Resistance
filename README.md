# Comparative-Analysis-of-blaTEM-Antibiotic-Resistance
Bioinformatics project involving sequence alignment, phylogenetic analysis, protein visualization, and molecular docking of clavulanic acid with TEM-1 beta-lactamase.

This project investigates antibiotic resistance associated with the blaTEM gene using bioinformatics and molecular docking approaches.

The study combines sequence analysis, phylogenetic analysis, protein visualization, and molecular docking to understand the interaction between TEM-1 beta-lactamase and clavulanic acid.

Objectives
Analyze bacterial sequences carrying the blaTEM resistance gene.
Perform Multiple Sequence Alignment (MSA).
Construct a phylogenetic tree.
Visualize the 3D structure of TEM-1 beta-lactamase.
Identify protein binding pockets.
Perform molecular docking with clavulanic acid.
<img width="2009" height="2377" alt="3DTM cavitie" src="https://github.com/user-attachments/assets/0a473b5d-d40b-4e62-8472-f162c9edf937" />


Methodology
1. Sequence Collection
Bacterial blaTEM sequences were obtained from NCBI in FASTA format.
2. Multiple Sequence Alignment
Sequences were aligned using Clustal Omega and visualized in Jalview.
3. Phylogenetic Analysis
Evolutionary relationships among the selected bacterial sequences were analyzed using a phylogenetic tree.
4. Protein Structure Retrieval
TEM-1 beta-lactamase structure (PDB ID: 3DTM) was obtained from the Protein Data Bank.
5. Protein Visualization
The protein structure was visualized using PyMOL.
6. Molecular Docking
Clavulanic acid was docked against TEM-1 beta-lactamase using CB-Dock2.






Tools Used
NCBI
Clustal Omega
Jalview
Protein Data Bank (PDB)
PyMOL
CB-Dock2


Results
Multiple sequence alignment successfully identified conserved and variable regions.
Phylogenetic analysis revealed evolutionary relationships among bacterial sequences.
TEM-1 beta-lactamase was visualized in three dimensions.
Five binding cavities were detected by CB-Dock2.
Best docking result observed in cavity C4.

Pocket	Vina Score (kcal/mol)
C1	-5.7
C2	-5.3
C3	-5.2
C4	-6.2
C5	-4.8



Conclusion
The project demonstrated how sequence analysis, phylogenetic analysis, protein visualization, and molecular docking can be integrated to study antibiotic resistance mechanisms. Molecular docking indicated favorable binding of clavulanic acid to TEM-1 beta-lactamase, supporting its role as a beta-lactamase inhibitor.
