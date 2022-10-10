## Overview

### Beware of PDB numbering..

Exporting data to molecular graphics programs is easy with Deuteros and we support export to PyMOL and Chimera. 

The way this works is that the data within Deuteros is formatted into either a PyMOL `.pml` file or Chimera `.py` file that performs the formatting of molecular graphics to help users visualise their data on structures.

Before using this facility however, it is worth noting that users should be familiar with how residues are numbered within structure files such as PDBs before using this facility. Residues in PDBs do not necessarily start at index 1 in structure files, and the same residues in the same proteins may have different numberings - all of this is dependent on the authors depositing structures and that is also to say that there is no mechanism in place to use consistent numbering schemes. Typically crystallographers will inherit the numbering of the sequence used for crystallisation, however this is also complicated by the presence of N-terminal tags, or missing residues, or mutant proteins which introduce inconsistencies between different depositions of the _same_ protein. 


