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

The `Peptide Tree` on the left of the UI displays a list of peptides that were imported from the selected states. Clicking on any peptide will generate a `Kinetics Plot` in the main UI area: 

![main_peptide-273](https://user-images.githubusercontent.com/25254365/194907802-91c7e05d-92ee-45fe-9e92-8f9c70807e2a.png)

The `kinetics plot` displays the deuterium uptake over exposure for a selected peptide, comparing the two selected states. The solid lines trace the average uptake level, while the dashed line indicate the intervals for the selected confidence level. Error bars are shown if multiple replicates were found for the datapoint. 

The `legend` in the top left displays the identity of the peptide as well as its charge state and back exchange level if applicable. `(Not corrected)` indicates that back exchange correction was not performed for this peptide and is not an error. 

The lower portion of the UI houses some configuration options for the kinetics plot, including options for changing the exposure axis to log time and different visualisation options for the plot itself. 

![main_kinetics_options](https://user-images.githubusercontent.com/25254365/194909253-21e175ed-5f22-4fd9-96fb-555cefe6cd43.png)

#### Statistical configurations

Within the options panel, the `Statistics` sub panel contains some options for the user to select a statistical model to apply to the kinetics data. By default the select model is `Peptide` which refers to the linear model developed and published alongside Deuteros 2.0. 

There are two statistical models available:
- `Peptide` - refers to our in-house developed model. Calculates confidence intervals and significance for each peptide separately.
- `Global` - refers to the global significance threshold model described in Hageman & Weis, 2019. Applies a blanket threshold across all peptides. Datapoints in two states with an uptake difference greater than the threshold are deemed as significant differences. The threshold is calculated from all peptides in the dataset. 

The `alpha` dropdown menu allows the user to select a different confidence level to use for statistical evaluation. Decreasing the value of `alpha` increases the confidence level of the evaluation (e.g. `alpha` of 0.001 indicates a 99.9% confidence level) and will result in wider confidence intervals shown on the plot, and a larger difference in uptake between two states will be expected for statistical significance. 

If using the 'Peptide' model, a peptide statistics window will spawn, showing details of each timepoint comparison between the two states:

![main_peptide_statistics](https://user-images.githubusercontent.com/25254365/194911424-33ab72fe-e375-4924-9902-c78089e6d25f.png)

The top panel shows the significance of uptake for the selected `State A` datapoints compared to the reference/0 timepoint, i.e. did any significant uptake occur across the measured exposure times?

The bottom panel shows the significance of uptake for exposure times between the two states and asks, is there a significant difference in uptake between timepoints t of states A and B? 

The `significance` column shows the level of significance which is represented by the number of asterisks "*":
- `*` : ≥95% significance
- `**` : ≥98% significance
- `***` : ≥99% significance
- `****` : ≥99.9% significance

### Global Plots

Global plots that show global trends across all peptides are housed in the `Global Plots` tab which has three main sections:
- `Coverage` - for plotting coverage/redundancy/barcode plots
- `Advanced` - for Woods/Volcano/statistical plots
- `Molecular graphics` - for exporting results to molecular graphics

![main_global](https://user-images.githubusercontent.com/25254365/194913125-59697dca-238a-4a35-9ea2-00548527ac6d.svg)

#### Coverage Plots
The purpose of coverage plots is to demonstrate experimental peptide coverage across the full protein length, as this in itself is an important description of an HDX experiment (users may be using this facility to compare digestion enzyme trials for workflow optimisation for example). 

Coverage plots come in several flavours in Deuteros and the configuration options are spread across `Plot type` and `Data type` dropdown. `Plot type` options include plotting coverage-style data for `States A/B`, either `State A` or `State B` as well as `Common` which show only peptides common between two states, or `Comparative` which shows both states condensed into a single plot. 

Options such as `Peptides`, `Border`, `Spacing` and `Thickness` are for controlling some visual elements, such as whether to draw borders around each peptide, or increase the spacing between them. 

##### Coverage Plot
`Plot type`: `States A/B`, `Data type`: `Coverage`
![global_coverage_coverage_AB](https://user-images.githubusercontent.com/25254365/194917380-d9d35bec-a42c-4658-ad8c-9f46ee4240f6.png)

The coverage plot shows the range of each peptide as well as how well an area is covered by the experiment. Areas that are not resolved by the experiment are shown in grey. 

##### Redundancy Plot
`Plot type`: `States A/B`, `Data type`: `Redundancy`

![global_coverage_redundancy_AB](https://user-images.githubusercontent.com/25254365/194916177-7b7dc265-1b3c-4223-883f-7ea67f84d047.png)

The redundancy plot expands on the coverage plot, by using a colour gradient to represent redundancy. Areas depicted in yellow are those most covered by peptides, while blue areas are covered by few. 

##### Barcode Plot
`Plot type`: `States A/B`, `Data type`: `Barcode DU`
![global_coverage_barcode_AB](https://user-images.githubusercontent.com/25254365/194917777-3b383949-1c36-4169-8b19-cef7d7ea955f.png)

Barcode plots are interactive plots that use either Deuterium Uptake `DU` or Relative Uptake `RU` data. The top panel of the barcode plot displays the mean uptake for `State A` while the bottom panel displays mean differential uptake between the two states. The colour gradient indicates the change in deuteration level as a function of time (y-axis), for each residue position (x-axis). Although the numbers appear crowded, the plot is interactive and hovering over the barcode cells will spawn tooltips that show additional information about the residue. 

##### Common & Comparative
`Plot type`: `Common`, `Data type`: `Redundancy`
![global_coverage_common](https://user-images.githubusercontent.com/25254365/194918600-833049ca-17a6-4098-97b5-ef1d4cfba6d7.png)

The `common` plot type displays either simple binary coverage or redundancy data. Only peptides that are common between the two states are displayed.

`Plot type`: `Comparative`
![global_coverage_comparative](https://user-images.githubusercontent.com/25254365/194918625-9921c139-60a2-43e3-981b-cfed27ac6d1c.png)

The `comparative` plot displays the union of peptides across both states, while using blue/pink/orange to indicate if a peptide is only in `State A`, `State B` or found in both. 

### Advanced Plots

Advanced plots consist of some of the main plot types of Deuteros. Central to this section are the `Woods` and `Volcano` plots which allow a global view of the differential uptake experiment as well as applied statistics. 

The main configuration of the `advanced plot` section is the `Peptide` dropdown menu where users can select to use either the `peptide` linear model or the `hybrid` statistical test (Hageman & Weis, 2018) which uses a two-pronged approach to evaluate significance. 

##### Woods Plot
`Statistics`: `Peptide`, `Plot type`: `Woods Differential`
![global_advanced_woods_peptide](https://user-images.githubusercontent.com/25254365/194919970-8ea2c99d-bb3e-44bc-b5ee-8598a9193d4c.png)

The `Woods plot` displays on its x-axis the residue numbers, and y-axis the signed differential uptake (±ΔDU). Each peptide is represented by a variable length bar that demarcates the peptide length and limits, and its vertical height represents the ΔDU magnitude.

In a Deuteros `Woods plot`, colours are used to indicate whether peptides are 'protected', 'deprotected' or exhibit no statistical difference between the two states. `Protected` and `deprotected` denote whether peptides have a statistically significant difference in uptake in `State B` compared to `State A`, and whether that difference lead to a negative change, i.e., the region of the peptide exhibits a lowered deuterium uptake following the perturbation in `State B` compared to `State A` and was `protected` against deuterium exchange, and vice versa. Repeated peptides in the same region, showing a repeated and statistically significant change in ΔDU can be interpreted as a meaningful result. 

The `Peptide` significance test uses multiple regression to fit deuterium uptake kinetics to a linear model. It is applied per-peptide in contrast to the `Hybrid` method. The significance of comparisons are additionally FDR-corrected using the Benjamini-Hochberg procedure. Details of the method are described in the [Deuteros 2.0 publication](https://academic.oup.com/bioinformatics/article/37/2/270/5877424).



