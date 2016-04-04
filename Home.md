RosettaSurface2 - Manual
========================

Author: Weilong Zhao
Last commit:
Credits for RosettaSurface application go to David Masica, Mike Pacella, and Jeff Gray @ JHU

Overview
--------

 1. Preparation Knowledge
 2. Software Packages
 3. Making the input PDB files
 4. Setting up RosettaSurface running files
 5. Running RosettaSurface
 6. Post-processing tips

Preparation Knowledge
---------------------
Rosetta is a software suite originally developed by David Baker's group at U Washington. It utilizes the basic principle of sequence alignment and fragment picking to predict the three-dimensional crystal structure of protein sequence and also can be used to model the docking of ligands or peptides to antibody/antigen. 

**RosettaSurface(RS)** is developed based on the Rosetta but it contains a different docking object, which is the solid surface of interest. The basic principle of RS contains three steps:

	1. Centroid mode relaxation to fold the backbone of a given sequence.
	2. Full-atom mode optimization to obtain the lowest energy conformations of side chain orientation.
	3. The docking of the solid surface object to the optimized protein structure.

 


