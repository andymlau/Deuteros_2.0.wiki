The main interface of Deuteros consists of three main sections: 
1. The `Data Import` box
2. Data tabs
3. The main panel

![main_overlay](https://user-images.githubusercontent.com/25254365/194899121-949a4413-ca22-4a62-85d4-83249575e58a.svg)

# 1. Data Import box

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

# 2. Data tabs

The data tabs allow movement between different facilities in Deuteros, including the main `Kinetics plot` panel, `Global plots` where coverage and differential plots can be generated, `Data Tables` which show the data processed in Deuteros, and `File conversion` which contains a tool for converting between different file types.


# 3. Main Panel

The main panel in the main GUI window is for displaying peptide uptakes and generating `kinetics plots`. Continue to [Tutorial 2](https://github.com/andymlau/Deuteros_2.0/wiki/Tutorial-2:-Working-with-Kinetics-Plots) to learn how `kinetics plots` work.