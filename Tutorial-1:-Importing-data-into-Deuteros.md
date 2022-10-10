### Prerequisites
A copy of the XylE example data can be found in the repository in example_data/XylE_cluster_example.csv.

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
