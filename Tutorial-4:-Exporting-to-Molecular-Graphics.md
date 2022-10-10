## Overview

Exporting data to molecular graphics programs is easy with Deuteros and we support export to PyMOL and Chimera. 

The way this works is that the data within Deuteros is formatted into either a PyMOL `.pml` file or Chimera `.py` file that performs the formatting of molecular graphics to help users visualise their data on structures.


### Beware of PDB numbering..

Before using this facility however, it is worth noting that users should be familiar with how residues are numbered within structure files such as PDBs before using this facility. Residues in PDBs do not necessarily start at index 1 in structure files, and the same residues in the same proteins may have different numberings - all of this is dependent on the authors depositing structures and that is also to say that there is no mechanism in place to use consistent numbering schemes. Typically crystallographers will inherit the numbering of the sequence used for crystallisation, however this is also complicated by the presence of N-terminal tags, or missing residues, or mutant proteins which introduce inconsistencies between different depositions of the _same_ protein. 

Why is this worth mentioning? The availability of solved structures for some targets may mean that multiple PDBs are available. Deuteros exports residue numbers which it inherits from the DynamX cluster file - values that are "set in stone" very early on in the HDX workflow and are non-trivial to change later on. As residue numberings in different PDBs might be inconsistent with one another, applying the same HDX data to different structures will lead to different and most likely _wrong_ interpretations - something that we are keen for users to avoid doing. 

### Before starting

We recommend that users perform a sequence numbering check before using Deuteros's molecular graphics export feature.

To identify any misalignment in the sequence numbering of the HDX and PDB sequences, we recommend that users conduct a sequence alignment between the two sequences in order to make sure that the correct PDB residues are inheriting data from the correct HDX regions. Sequence alignment can be performed using a server such as [T-Coffee](https://tcoffee.crg.eu/apps/tcoffee/do:regular). 

![t_coffee_xylE](https://user-images.githubusercontent.com/25254365/194954500-6a220a8f-be4a-4192-83bd-565dfabb1f6c.png)

The alignment result for the mutant XylE (E397Q) sequence and PDB sequence (4GBY) indicate that there are no missing residues, insertions and that both sequences begin on the residue. The only difference is the GLU -> GLN substitution at position 397 (the sequence says Q but looks like O):

![Screenshot 2022-10-10 at 22 24 46](https://user-images.githubusercontent.com/25254365/194954613-4e5362f0-b73d-452c-acad-d6132a16068a.png)

If there are discrepancies between the ordering of the two sequences, you will need to manually edit either of the two files (HDX sequence or PDB sequence) to match (usually the latter is easier to edit). (If editing the PDB sequence, this can be done using software such as PyMOL's `resv` command)

### Visualisation in PyMOL

The `Export to Molecular Graphics` panel in Deuteros contains configurations to export peptide data into a format that can be read by PyMOL. This is done by generating a `.pml` file that can be dragged into the PyMOL window directly in order to colour the structure in various meaningful ways. 

The `Export to` dropdown menu can be toggled between either `PyMOL` or `Chimera`. 
The `Chain` text box allows the user to specify which chain they would like to be formatted in the selected program. By default this is set to `A,B,C` to illustrate multi-chain formatting, however should be changed to reflect the chain in the PDB of interest. 

For this tutorial we will be using PDB [4GBY](https://www.rcsb.org/structure/4GBY) which is a 2012 structure of XylE in complex with the xylose ligand. The XylE molecule is chain A of the PDB file, so `Chain` should be set to 'A' in Deuteros. 

The `Export Coverage data` and `Export Advanced data` are checkboxes which tell Deuteros to export `Coverage` and/or `Advanced plot` data when the `Export` button is pressed. 

The `Coverage` and `No coverage` dropdown menus allow the user to select a colour to represent regions resolved and not-resolved in the experimental HDX data. 

The `Redundancy` dropdown likewise allows the user to select a colour gradient to use for representing redundancy information, similar to the `Redundancy` coverage plot. The default colour scheme `parula` is identical to the gradient used for the `coverage plot` section. 

<div align="center">
  <img src="https://user-images.githubusercontent.com/25254365/194956215-82c33c6b-cd48-46c4-8788-ae9f92b9782b.png" width="250">
</div>

Pressing `Import` will generate two `.pml` files in the same directory as the input data (`XX`: input file prefix):
- `XX_advanced_Woods Differential_PyMOL.pml`
- `XX_coverage_output_PyMOL.pml`

Open the 4GBY structure in PyMOL. Dragging one or both of the `.pml` files onto the structure, will apply the formatting.
Note: Depending on which operating system you are using, your version of PyMOL might not allow dragging. If so, open the `.pml` file using the `File` -> `Open..` menu button. 

![Screenshot 2022-10-10 at 22 43 04](https://user-images.githubusercontent.com/25254365/194956805-46a0add8-325f-4f84-8e08-e6b0a5090b1a.png)

The above shows the structure of XylE with coloration applied to reflect data within Deuteros (the data shown in the screenshot is the `Redundancy` data for `Common` peptides).

The state buttons in the bottom left of the PyMOL window allow toggling between different data types:

<div align="center">
  <img src="https://user-images.githubusercontent.com/25254365/194956930-d964cb23-1c04-44ba-925d-235ebb0075d2.png" width="250">
</div>

For `coverage plots`, Deuteros will output common `plot types` such as `coverage` and `redundancy` for each state as well as for `common` peptides between them. 

For `advanced plots`, Deuteros will only output the currently displayed plot, i.e. if a `Woods differential` plot was last generated, using the `hybrid` statistical model, the output `.pml` files will contain this data. This is also to say that any colouring will reflect peptides that are statistically treated by Deuteros.

![Screenshot 2022-10-10 at 22 46 35](https://user-images.githubusercontent.com/25254365/194957193-c863b54a-9c47-4b10-8dc2-b35aa8af82a3.png)

Also, recall that the multiple peptides may exist in the dataset for the same residues, while not every peptide will exhibit a statistically significant uptake difference. In these cases, `red`/`blue` colouration will be applied to a residue as long as it is occupied by at least one peptide. In cases where a residue is found in both a `protected` and `deprotected` peptide simultaneously, the residue will be coloured `green`. 

### Visualisation in Chimera

Visualisation in Chimera is largely the same as in PyMOL, however as Chimera lacks state buttons as well as the drag-n-drop UI feature, getting `.py` files into Chimera is a bit more manual. 

Exporting to Chimera will generate 9 files in total, each containing a different colouration scheme:
- `XX_advanced_Woods Differential_Chimera_0.5.py`
- `XX_advanced_Woods Differential_Chimera_5.py`
- `XX_advanced_Woods Differential_Chimera_30.py`
- `XX_coverage_common_Chimera.py`
- `XX_coverage_XylE E397Q_Chimera.py`
- `XX_coverage_XylE WT_Chimera.py`
- `XX_redundancy_common_Chimera.py`
- `XX_redundancy_XylE E397Q_Chimera.py`
- `XX_redundancy_XylE WT_Chimera.py`