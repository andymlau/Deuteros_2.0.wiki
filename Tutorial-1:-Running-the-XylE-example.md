### Tutorial
This tutorial will cover how to import and generate different visualisations for the XylE example file. 

### Prerequisites
A copy of the XylE example data can be found in the repository in example_data/XylE_cluster_example.csv.

### Starting off

The main interface of Deuteros consists of three main sections: 
1. The `Data Import` box
2. Data tabs
3. The main panel

![main_overlay](https://user-images.githubusercontent.com/25254365/194899121-949a4413-ca22-4a62-85d4-83249575e58a.svg)

#### Data Import

The `Data Import` box handles the import of data into Deuteros, as well as allowing the user to select experimental states to compare and visualise. 

<div align="center">
  <img src="https://user-images.githubusercontent.com/25254365/194901284-9bfd03c5-f754-4a07-a8c1-7536f2a046c2.svg" width="600">
</div>

For most analysis, the user will need to interact with 5 points:
- The `cluster` browse button - where the user browses to their input file.
- The `Protein` dropdown box - for the selection of a protein within the cluster file.
- The `State A` and `State B` dropdown boxes - for the user to select which experimental states to analyse.
- `Residues` limits - for the user to set the range of residues in the target. 
- The `Import` button which should be pressed after finalising any setting changes in the `Data Import` box. 

**Note**: The `BX Correction` and `Deuterium (%)` menus are only required for back exchange correction (requires additional data). Check the back exchange tutorial for more information.

## Tutorial

### Importing Data

1. Browse to XylE_cluster_example.csv. `XYLE_ECOLI` will automatically be selected. 
2. Set `State A` to the wild-type/reference state by selecting `XylE WT`
3. Set `State B` to the mutant/changed state by selecting `XylE E397Q`
4. Enter the residue range 1 and 491 into the `Residues` boxes.
5. Press `Import` to start processing.

**Note**: `State B` should always be set to the **perturbed state**, otherwise differential comparisons will be the wrong way around! 

<div align="center">
  <img src="https://user-images.githubusercontent.com/25254365/194904092-d5b29ad5-1b58-48ec-bd60-3862aec4231f.png" width="400">
</div>

The above uiwindow will appear to show what Deuteros is doing. This step might take up to 30 seconds to complete.

During import, a number of warning boxes might appear depending on the data in your cluster file. These are not errors, but let the user know what has happened to their data during processing to improve transparency. 

<div align="center">
  <img src="https://user-images.githubusercontent.com/25254365/194906041-e3c37bc9-bec8-4d50-bc2a-05a454b98e76.png" width="400">
</div>

The `154 peptides were removed` error above indicates that 154 datapoints were removed. This value can be large as a "datapoint" here refers to any replicate, charge state or "peptide-timepoint" (MNTQY at 5s and 30s are two unique datapoints, for example). As both states were selected during import, any charge states/peptide-timepoints which are not common between both states would need to be removed before any downstream comparison. As the warning states, any removed datapoints can be found within the `Removed Peptides` table in the `Data Tables` tab. The `Reason` column of the table will display what the reason for removal:

![main_removed_table](https://user-images.githubusercontent.com/25254365/194906822-34f4a52c-1f96-4ba5-a741-b8543c08b327.png)

Following successful data import, the Deuteros GUI should look like this: 

![main_after_import](https://user-images.githubusercontent.com/25254365/194906978-5fc3347f-bb4f-41bf-88f4-6117ad43b9c3.png)

### Plotting Kinetics

The `summary box` in the top left of the UI displays useful information about the imported states. It follows the format recommended by XX by including information about peptide redundancy, uptake standard deviation as well as back exchange statistics if applicable. 

The `Peptide Tree` on the left of the UI displays a list of peptides that were imported from the selected states. Clicking on any peptide will generate the `Kinetics Plot` in the main UI area. 

![main_peptide-273](https://user-images.githubusercontent.com/25254365/194907802-91c7e05d-92ee-45fe-9e92-8f9c70807e2a.png)
