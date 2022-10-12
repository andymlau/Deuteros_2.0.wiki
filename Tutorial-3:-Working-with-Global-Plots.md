Global plots that show global trends across all peptides and are housed in the `Global Plots` tab which has three main sections:
- `Coverage` - for plotting coverage/redundancy/barcode plots
- `Advanced` - for Woods/Volcano/statistical plots
- `Molecular graphics` - for exporting results to molecular graphics

![main_global](https://user-images.githubusercontent.com/25254365/194913125-59697dca-238a-4a35-9ea2-00548527ac6d.svg)

# Coverage Plots
The purpose of coverage plots is to demonstrate experimental peptide coverage across the full protein length, as this in itself is an important description of an HDX experiment (users may be using this facility to compare digestion enzyme trials for workflow optimisation for example). 

Coverage plots come in several flavours in Deuteros and the configuration options are spread across `Plot type` and `Data type` dropdown menus. `Plot type` options include plotting coverage-style data for `States A/B`, either `State A` or `State B` as well as `Common` which show only peptides common between two states, or `Comparative` which shows both states condensed into a single plot. 

Options such as `Peptides`, `Border`, `Spacing` and `Thickness` are for controlling some visual elements, such as whether to draw borders around each peptide, or increase the spacing between them. 

## Coverage Plot
`Plot type`: `States A/B`, `Data type`: `Coverage`
![global_coverage_coverage_AB](https://user-images.githubusercontent.com/25254365/194917380-d9d35bec-a42c-4658-ad8c-9f46ee4240f6.png)

The coverage plot shows the range of each peptide as well as how well an area is covered by the experiment. Areas that are not resolved by the experiment are shown in grey. 

## Redundancy Plot
`Plot type`: `States A/B`, `Data type`: `Redundancy`

![global_coverage_redundancy_AB](https://user-images.githubusercontent.com/25254365/194916177-7b7dc265-1b3c-4223-883f-7ea67f84d047.png)

The redundancy plot expands on the coverage plot, by using a colour gradient to represent redundancy. Areas depicted in yellow are those most covered by peptides, while blue areas are covered by few. 

## Barcode Plot
`Plot type`: `States A/B`, `Data type`: `Barcode DU`
![global_coverage_barcode_AB](https://user-images.githubusercontent.com/25254365/194917777-3b383949-1c36-4169-8b19-cef7d7ea955f.png)

Barcode plots are interactive plots that use either Deuterium Uptake `DU` or Relative Uptake `RU` data. The top panel of the barcode plot displays the mean uptake for `State A` while the bottom panel displays mean differential uptake between the two states. The colour gradient indicates the change in deuteration level as a function of time (y-axis), for each residue position (x-axis). Although the numbers appear crowded, the plot is interactive and hovering over the barcode cells will spawn tooltips that show additional information about the residue. 

## Common & Comparative
`Plot type`: `Common`, `Data type`: `Redundancy`
![global_coverage_common](https://user-images.githubusercontent.com/25254365/194918600-833049ca-17a6-4098-97b5-ef1d4cfba6d7.png)

The `common` plot type displays either simple binary coverage or redundancy data. Only peptides that are common between the two states are displayed.

`Plot type`: `Comparative`
![global_coverage_comparative](https://user-images.githubusercontent.com/25254365/194918625-9921c139-60a2-43e3-981b-cfed27ac6d1c.png)

The `comparative` plot displays the union of peptides across both states, while using blue/pink/orange to indicate if a peptide is only in `State A`, `State B` or found in both. 

# Advanced Plots

Advanced plots consist of some of the main plot types of Deuteros. Central to this section are the `Woods` and `Volcano` plots which allow a global view of the differential uptake experiment as well as applied statistics. 

The main configuration of the `advanced plot` section is the `Peptide` dropdown menu where users can select to use either the `peptide` linear model or the `hybrid` statistical test (Hageman & Weis, 2018) which uses a two-pronged approach to evaluate significance. Choosing either `peptide` or `hybrid` will affect the underlying data and peptide classification, while choosing the `plot type` will only affect visualisation.

## Woods Plot
`Statistics`: `Peptide`, `Plot type`: `Woods Differential`
![global_advanced_woods_peptide](https://user-images.githubusercontent.com/25254365/194919970-8ea2c99d-bb3e-44bc-b5ee-8598a9193d4c.png)

The `Woods plot` displays on its x-axis the residue numbers, and y-axis the signed differential uptake (±ΔDU). Each peptide is represented by a variable length bar that demarcates the peptide length and limits, and its vertical height represents the ΔDU magnitude.

In a Deuteros `Woods plot`, colours are used to indicate whether peptides are 'protected', 'deprotected' or exhibit no statistical difference between the two states. `Protected` and `deprotected` denote whether peptides have a statistically significant difference in uptake in `State B` compared to `State A`, and whether that difference lead to a negative change, i.e., the region of the peptide exhibits a lowered deuterium uptake following the perturbation in `State B` compared to `State A` and was `protected` against deuterium exchange, and vice versa. Repeated peptides in the same region, showing a repeated and statistically significant change in ΔDU can be interpreted as a meaningful result. 

The `Peptide` significance test uses multiple regression to fit deuterium uptake kinetics to a linear model. It is applied per-peptide in contrast to the `Hybrid` method. The significance of comparisons are additionally FDR-corrected using the Benjamini-Hochberg procedure. Details of the method are described in the [Deuteros 2.0 publication](https://academic.oup.com/bioinformatics/article/37/2/270/5877424). 

Woods plots are available under both the `Peptide` and `Hybrid` test modes, however display slightly different information depending on the test:

`Statistics`: `Hybrid`, `Plot type`: `Woods Differential`
![global_advanced_woods_hybrid](https://user-images.githubusercontent.com/25254365/194925429-1e3a465e-028c-4022-8213-30193ff75377.png)

Using the `hybrid` test adds a pair of dashed lines centered on a ΔDU of 0 that demarcate the confidence intervals for the selected confidence level. The confidence level can be changed using the `alpha` dropdown menu. An `alpha` of 0.01 translates to a confidence level of 99% and can be calculated using $confidence = (1 - \alpha) * 100$. The header of each subplot additionally shows the calculated significant threshold in Daltons, for each timepoint. A threshold of 0.27 Da indicates that a significant change in uptake between the two states must exceed this threshold value in uptake. 

In addition to the threshold value, the `Hybrid` test uses a second Welch's t-test to evaluate significance at the specified `alpha`. Only peptides which pass both criteria are displayed in red/`deprotected` or blue/`protected` coloration.

## Volcano Plot
`Statistics`: `Hybrid`, `Plot type`: `Woods Differential`
![global_advanced_hybrid_volcano](https://user-images.githubusercontent.com/25254365/194949832-5efcdac1-9b8a-45eb-afaf-e1067d1b2897.png)

Similar to the `woods plot`, each datapoint of the `volcano plot` represents a single peptide in the differential comparison. Along the x-axis is the signed ΔDU magnitude and along the y-axis is the $log_{10}(p)$ probability value which describes the likelihood of significance being down to chance. 

Significance is demarcated by dashed lines on both axes. Peptides which are designated as `protected` and `deprotected` are those found outside the dashed lines based on both statistical criterion. 

Both the `volcano plot` and `woods plot` display the same data and hence the `volcano plot` is inherently better suited to display as it shows both axes that are used for determining significance.

## Butterfly Plot
`Statistics`: `Hybrid`, `Plot type`: `Butterfly Differential`
![global_advanced_hybrid_butterfly](https://user-images.githubusercontent.com/25254365/194949843-0fdd041d-ef13-412e-8b15-533d7ed56221.png)

The butterfly plot is another differential plot style that was inherited from DynamX. `State A` and `State B` are reflected along the horizontal axis and each exposure level is traced out using a continuous line. The x-axis displays the peptide index, i.e. an ordered list of peptides that do not show identity or range in contrast to the other two plot styles. Like the `Woods plot`, a dashed line about 0 demarcates the intervals for the selected confidence level.

## Plots without statistics

A number of plotting styles are also available for non-statistically treated data. These are available under `plot type` when `Statistics` is set to `None`. These are different variations of `woods` and `butterfly` plots which display either single or differential states on their respective axes, without applying coloration for significance classification. 

### Woods Double with no statistics
`Statistics`: `None`, `Plot type`: `Woods Double`
![global_none_woods_double](https://user-images.githubusercontent.com/25254365/195316894-1a2af81a-1f35-48f1-bf23-518af91302d6.png)

### Butterfly Double with no statistics
`Statistics`: `None`, `Plot type`: `Butterfly Double`
![global_none_butterfly_double](https://user-images.githubusercontent.com/25254365/195317021-b9d0fa36-dc78-4c60-907f-803fe3f18e4d.png)

### Woods Differential with no statistics
`Statistics`: `None`, `Plot type`: `Woods Differential`
![global_none_woods_differential](https://user-images.githubusercontent.com/25254365/195317043-65138c37-3a6e-4f21-ad49-eab1a2ce4c89.png)

### Butterfly Differential with no statistics
`Statistics`: `None`, `Plot type`: `Butterfly Differential`
![global_none_butterfly_differential](https://user-images.githubusercontent.com/25254365/195317060-1639cd97-6062-4a4c-bade-9a33cbed18cb.png)

## Highlighting regions

The `Highlight` text box allows users to highlight specific regions of plots. This is available for `Woods` plots only, as this is the only plot type that uses residue numbering along the x-axis. This is useful for displaying areas significant to the perturbed state, or to highlight transmembrane regions in membrane proteins for example. 

To highlight a range of residues, enter into the text box the lower and upper residue values delimited using a dash `-`: 
```
100-200
```
The highlight facility also supports multiple ranges - to do this, separate the ranges using commas `,`:
```
100-200,300-400
```

![global_advanced_highlighting](https://user-images.githubusercontent.com/25254365/194950912-5675f03a-3ee5-4e11-add3-6e690b7ff443.png)

To highlight a single residue, enter the residue number as a range around the intended residue. This is due to a single residue being usually too thin to see as a single line. For example, to highlight residue 397 which is the mutant residue in the XylE dataset, enter `395-399` (397±2 residues):

![global_advanced_highlighting_397](https://user-images.githubusercontent.com/25254365/194951429-ba9630c1-f72e-441c-958a-e7eb472f0138.png)

To learn more about exporting data to molecular graphics such as PyMOL, follow the next tutorial [here](https://github.com/andymlau/Deuteros_2.0/wiki/Tutorial-4:-Exporting-to-Molecular-Graphics).



