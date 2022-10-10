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
