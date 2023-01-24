Welcome to the [nipalsMCIA](https://github.com/Muunraker/nipalsMCIA) wiki! On this page, we have the current list of tasks. Please visit [[Development-Notes|Development Notes]] for code that is important for development of our package and [[Supplemental-Documents|Supplemental Documents]] for additional documents.

## Task List

### Joaquin
- [ ] Finish the Bioinformatics Tutorial
- [x] Explain custom colors
- [x] @Edel Upload single-cell data
- [x] Stitch together vignette 1
- [x] Fix coloring
- [x] Replace coloring with color_col
- [x] Replace color_func with color_pal

### Max & Anna
- [ ] Finish the Math tutorial
- [x] Make sure eigenvalues add up to one
- [x] Normalize eigenvalues by contribution to variance (block level processing)
- [x] Add different types of block-level preprocessing (Main included in \<paper> - divide by the number of columns, etc)
- [ ] @Max - Take another pass at math of vignette 1
- [x] Change block normalizing to variance not standard deviation (?) - Currently dividing by the stdev [sqrt(total variance)]
- [ ] Largest eigenvalue from result of NIPALS? - reduce the number of calculations by removing svds and using \<Max description> - speedup
- [x] Fix block variance calculation for all preprocessing methods

### Anna
- [ ] Add additional description to Vignette 3
- [ ] Add email to DESCRIPTION (in the list of authors)

### Edel
- [ ] Single cell vignette
	- [ ] General vignette
		- [ ] Explain how it connects to vignette 1
		- [ ] Add more explanatory text throughout
			- [ ] Explain each MCIA plot
		- [ ] Make a workflow diagram ([Whimsical](https://whimsical.com/mcia-vignette-2-XDboywf6zM1zFNLDmLMKch))
			- [ ] Add the log-transformation step
			- [x] Check that the colors work for color blindness
			- [ ] Give credit to Whimsical?
		- [ ] Explain what parts might change if the dataset or markers used is changed by a user (e.g. figure dimensions)
		- [ ] Have everyone else (@Anna, @Max and @Joaquin) try to run it as well
		- [ ] Paths [change](https://github.com/rstudio/rstudio/issues/2595) between inline and console printouts
		- [ ] Why are some of the code buttons missing?
		- [ ] Check if Seurat has to be included in the description
	- [ ] Code chunks and the notebook
		- [ ] Add code chunk dependencies
		- [ ] Set `out.width = "100%"`?
		- [ ] Use `knitr::kable()`?
		- [ ] Remove duplicate code and commented out code
		- [ ] Decide which code blocks to hide and which to show
		- [ ] Check that the tabset works properly
		- [ ] Copy code to the clipboard in the HTML?
	- [ ] Data Overview
		- [ ] Rda vs Rds objects
			- [ ] Check RDS vs RDA data file sizes
		- [ ] Save the metrics summary?
		- [ ] Consider using a different dataset with more distinct cell types?
			- [ ] Test the [Stoeckius data](https://www.bioconductor.org/packages/release/data/experiment/vignettes/SingleCellMultiModal/inst/doc/CITEseq.html#3_CITE-seq_dataset)
		- [ ] Remove all of the `piggyback` uploads
		- [x] Perhaps exclude the large data files (e.g. the processed or the annotated Seurat object)?
		- [ ] Find a way to auto-update the tag option in piggyback so it's the latest version
	- [ ] Data Specifics
		- [ ] TENxPBMCData
			- [ ] Add metadata from `rowData` and `colData`
			- [ ] Compare the MCIA results from using the SCE format vs. Seurat's format
			- [ ] Show how to read in 10x data using [DropletUtils](https://bioconductor.org/packages/3.16/data/experiment/vignettes/DropletTestFiles/inst/doc/motivation.html)?
			- [ ] Deal with `TENxPBMCData` package (add to DESCRIPTION or comment out)
			- [ ] Check for a license for use
		- [ ] For MCIA
			- [ ] Add in the "use of a suffix at the end of each variable name"?
	- [ ] Single cell analysis with Seurat
		- [ ] Make sure no crucial markers are missing from the db
		- [ ] Final pass of annotations
		- [ ] Match the violin plot colors with the UMAP
		- [ ] Properly cite the methods/code
		- [ ] Fix "## Warning: Cannot find identity NA"
		- [ ] Show how to reduce Seurat objects
	- [ ] MCIA
		- [ ] Double check the order of the cells
		- [ ] Double check that the metadata rows are being aligned properly with the input data
		- [ ] "block-level embedding of the mrna alone **does** give clusters, which we should expect.  We don't currently have an option to just plot one or another block, but it may be worth exploring."
		- [ ] Check why the ADT data is being so heavily weighted (`block_weights_heatmap`)
		- [ ] See what the results look like with just one data type (should resemble PCA)
		- [ ] Alphabetize the cell types in the projection plot
		- [ ] Match with the Seurat colors?
		- [x] Add plots from vignette 1 e.g. the scree plots of top features
		- [ ] Show the histograms from Anna's suggestion (justification for log-transformation)
		- [x] Fix the loadings plot having no colors
- [ ] Double check `get_colors`
- [ ] Switch to using [`setNames`](https://www.r-bloggers.com/2020/03/how-to-standardize-group-colors-in-data-visualizations-in-r/)?
- [ ] Try making a release notes file
- [ ] Experiment with where the legend plots in the figures?
- [ ] Check if committing images is a good idea
- [ ] Fix little issues from the `BiocCheck$notes` section
	- [ ] adding line break
	- [ ] `seq_along` instead of `1:...`
- [ ] Ask Susanna about which license she recommends

### All
- [ ] Merge code-development into master
- [ ] Discuss having unit tests
- [ ] Ask lab members to test out the package (tutorials or on some data if possible)
- [ ] Vignettes
	- [ ] Check for consistencies across vignettes
		- [ ] Language
		- [ ] Comments
		- [ ] Code chunk names
		- [ ] Loaded packages are actually being used
	- [x] Add links to mentioned sections in vignettes with `[section name]`
	- [ ] Final pass on styling (e.g. the date format under "Compiled:")
- [ ] Make sure all comments are cleaned up
	- [x] "## Should make into a function" in vignette 1
	- [ ] \<!-- Temporarily comment out pathway analysis -->
- [ ] Thoroughly implement R Code and Best Practices
  - [x] `<-` instead of `=`
  - [x] " instead of '
  - [ ] Proper file paths e.g. with `file.path` or `here::here()`
  - [ ] Named code chunks (make sure to use `-` instead of spaces)
  - [x] Code formatting e.g. spaces around `=`
  - [x] Extraneous spaces
  - [ ] Ensure parameter names are consistent across functions
  - [ ] Text formatting
  - [x] Specify which packages are being used with `::`
  - [ ] Check for typos
  - [x] Run lintr on everything
  - [ ] Make sure all of the figures have pre-set dimensions
  - [ ] Reorganize functions calls to have the arguments in the same order as in the documentation
- [ ] Use [download urls](https://docs.ropensci.org/piggyback/reference/pb_download_url.html) so we aren't dependent on loading in piggyback?
- [ ] Close any outstanding [issues](https://github.com/Muunraker/nipalsMCIA/issues)
- [ ] Update the `inst/CITATION` file
- [ ] Update the NEWS file
- [ ] Update the README (including images)
- [ ] Update DESCRIPTION
	- [ ] Include `rmdformats`?
	- [ ] Make sure that packages imported here are also in NAMESPACE
- [ ] Add a description to the GitHub page
	- [ ] Generate a GitHub pages website from the vignettes?
- [ ] Add ORCIDs (if relevant)
- [ ] Convert package to Bioconductor format (Notes in Development Notes page)
  - [ ] Submit a git issue to https://github.com/Bioconductor/Contributions
- [ ] Write bioinformatics note
  - [ ] Include how we show how to deal with single cell data
- [ ] Make a logo
- [ ] Check for color blindness
- [x] Change metadata_NCI60 to dataframe format 

## Minutes
### 2023.01.20 
- [x] @Anyone - Citation should just link to Github until we publish
- [x] @Anyone: Resolve all GitHub issues, we ended up using the wiki for issues more (A.K. note: I closed all issues, although they are still available for viewing - not sure if we can delete entirely...)
- [x] @Anna - Coloring for vis_ord_loadings() needs to be fixed
- [ ] @Edel - Asking about licenses to Susanna
  - Affero General Public License 3.0 seems good
- [ ] @Joaquin - Add back the license md file, license will be described by both this license file and within the DESCRIPTION file
- [ ] @Joaquin - Making a new repository called "nipalsMCIA-Dev" where we will put our developer notes and continue our mini-tutorials
- [ ] @Max - Merge the code-dev branch with main
- Note: It's possible to justify warnings and notes to Bioconductor
- Note: We will submit to Bioconductor really soon, run into problems, and fix them as necessary
- Note: During the Bioconductor downtime we will work on the note
- Note: nipalsCPCA is already implemented by using the global scores deflation strategy (MCIA uses the block loadings strategy)







