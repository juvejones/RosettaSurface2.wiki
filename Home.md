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

RS produces "_decoys_" after the three steps, which can be ranked based on their Rosetta Energy (~ 1 kcal/mol). Depending the size of the sequence, usually 1,000 to 100,000 decoys are needed to sample a sufficient conformation space. The lowest energy structure represents the most likely binding conformation; however, clustering of the output decoys are also needed to examine the property of the ensemble in which the lowest energy conformation is nested.

## Software Packages
The current version of Rosetta is Rosetta3 (https://www.rosettacommons.org/software/license-and-download); however, I believe it does not contain the **Surface** module explicitly. Mike Pacella in Jeff Gray's group at JHU has been working on developing and updating the Surface module in Rosetta3, and the patch files to customize Rosetta and build RS3 is available upon request juvejones@gmail.com ([License](https://els.comotion.uw.edu/express_license_technologies/rosettasurface) should be obtained). 

When testing the module I found that the calculation speed is significantly lower than RosettaSurface2, and there seems to be some bugs relating to the surface docking process as well. Therefore, for the sake of simplicity and efficiency, I will introduce the procedure for performing RS modeling using **RS version2**.

The executable is located at `/master/rosetta.gcc` and is a pre-compiled file. Simply copy it to your working directory and it should work.

Besides, Rosetta relies on a database to perform fragment alignment and physical potential calculation. The database folder is at `/master/rosetta_database`.

## Making the input PDB files
### Surface PDB
The original surface with a desired lattice plane can be built from Materials Studio or Crystal Maker. The size varies depending on peptide size; the thickness is at least 1 nm.

_Rename the atoms:_
* Change ATOM in the first column to HETATM
* Ca --> Ca2p
* H in OH --> Hha
* O in OH --> OHha
* O in PO4 --> OPha
* P in PO4 --> Pha

**Note: you don't need to assign Oxygen to the Phosphorus atom of the same residue.** For example, it is OK to keep the atom order as:
HETATM    1 Pha  MOL H   1       1.642  27.973   4.607
HETATM    2 Pha  MOL H   2       1.642  56.197   4.607
HETATM    3 Pha  MOL H   3      22.309  27.973   4.607
....
HETATM  870 OPha MOL H 870       2.875  37.271  10.458
HETATM  871 OPha MOL H 871       1.642  36.272   8.488
HETATM  872 OPha MOL H 872       1.642  35.194  10.731
Same thing for Oxygen and Hydrogen in OH residue, which is different from what we do for the gro file.

_Set the parameter for identify surface unit cell:_
Three lines are need to tell RS the positions of the three lattice points, A, B, and C. So one needs to find the three atoms which are aligned on the surface in such way:

<img src="http://i.imgur.com/crbnzVE.png?1" width = 313>

So A, B, C represent three identical points on three unit cell along the surface.

Copy the entire lines of the found three atoms (preferably Ca) from the HETATM section and paste them directly at the end of the surface PDB. Change the first column from HETATM to SURFA0, SURFA1, SURFA2. 

Now the `surface.pdb` should have lines with HETATM and three lines at the end.
An example is provided in `/master/input_files/surface.pdb`.
 
### Peptide PDB
Rosetta3 provides a convenient way to build the peptide PDB from sequence file (.fasta). The utility is called BuildPeptide (https://www.rosettacommons.org/manuals/archive/rosetta3.4_user_guide/d1/d25/_build_peptide.html). You are also free to use other tools to build `peptide1.pdb`.

1. Delete the side chain and keep only the backbone by the following command:

`egrep 'C | N | CA | O | CB' peptide1.pdb > peptide2.pdb`

2. If there is phosphorylation serine, change the amino acid residue name from SER to SEP.

### Combine the PDB files
1. Import `peptide2.pdb` and `surface.pdb` into VMD.
2. Move the peptide close to the center of the surface in parallel and translate the peptide about 10 nm away from the surface.
3. Save only `peptide2.pdb` to `peptide_shifted.pdb`
4. Combine the shifted peptide and the surface:
<pre><code>grep ATOM peptide_shifted.pdb > combine.pdb
echo TER >> combine.pdb    
cat surface.pdb >> combine.pdb    
echo TER >> combine.pdb
</code></pre>
5. In Rosetta convention, the sequence is named by a four-letter code similar to standard PDB. Therefore, rename `combine.pdb` to `t000.pdb`.


## Setting up RosettaSurface running files
Besides PDB, you need the following files to run RS:

1. `/input_files/t000_.fasta`. The underscore _ specifies which chain (t000A.fasta). Usually it is not specified. For SEP residue, there should be dot `.` after letter S.

2. Fragment files `/input_files/aat000_03_05.200_v1_3` and `/input_files/aat000_09_05.200_v1_3`. The 3-mer and 9-mer fragment files are used by RS to pick the reference structures from database according to 3-mer and 9-mer amino acid sequences.

3. The regions file `/input_files/t000.regions`. For a n-mer, the file should be like 
    1     n-1 (five spaces between 1 and n-1)

4. The resfile `/input_files/t000.resfile`. It lists the amino acid id and their classification.

**Note on generating fragment files:**

