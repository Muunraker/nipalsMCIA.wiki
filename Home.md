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
		- [x] Add an introduction section
			- [ ] Explain how it connects to vignette 1
		- [ ] Add more explanatory text throughout
			- [ ] Explain each MCIA plot
		- [x] Reorganize the vignette to make more sense (MCIA before Seurat)
		- [ ] Make a workflow diagram ([Whimsical](https://whimsical.com/mcia-vignette-2-XDboywf6zM1zFNLDmLMKch))
			- [x] Start it ("MCIA Vignette 2")
			- [x] Include it in the vignette (either in inst/img or in vignettes/images)
			- [x] Clean it up
			- [x] Add back which data files connect to what
			- [ ] Make the colors work for color blindness
			- [ ] Give credit to Whimsical?
		- [ ] Explain what parts might change if the dataset or markers used is changed by a user (e.g. figure dimensions)
		- [x] Make the names more distinctive in the sidebar e.g. “Deep dive: Seurat analysis”
		- [x] Look into adding links to the introduction section e.g. “If you have already processed your data, click here.”
		- [ ] Have everyone else (@Anna, @Max and @Joaquin) try to run it as well
		- [ ] Paths [change](https://github.com/rstudio/rstudio/issues/2595) between inline and console printouts
		- [ ] Why are some of the code buttons missing?
		- [ ] Check if Seurat has to be included in the description
	- [ ] Code chunks and the notebook
		- [ ] Add code chunk dependencies
		- [x] Add `eval = TRUE` (for now) to chunks that are under active development/testing
		- [x] Remove `eval = FALSE` from individual chunks once everything works properly
		- [x] Name all of the code chunks
		- [x] Experiment with other notebook options (e.g. like with the table of contents)
		- [x] Remove `library(tidyverse)` (and rewrite associated code) or include it in the package
		- [x] Display the required packages
		- [ ] Set `out.width = "100%"`?
		- [ ] Use `knitr::kable()`?
		- [ ] Remove duplicate code and commented out code
		- [ ] Decide which code blocks to hide and which to show
		- [ ] Check that the tabset works properly
	- [ ] Data Overview
		- [x] Test out the inclusion of single-cell data (from various sources)
		- [x] Check the data sizes
		- [x] Choose variable names (e.g. `data` vs. `data_sc` vs. `data_blocks_sc`)
		- [ ] Rda vs Rds objects
			- [ ] Error when running 'Check': _Please use e.g. ‘inst/extdata’ for non-R data files_
			- [x] Try saving multiple objects into a single Rda file
			- [ ] Check RDS vs RDA data file sizes
			- [x] Fix the piggyback upload
		- [x] Save the metadata as well
		- [ ] Save the metrics summary?
		- [ ] Consider using a different dataset with more distinct cell types?
			- [ ] Test the [Stoeckius data](https://www.bioconductor.org/packages/release/data/experiment/vignettes/SingleCellMultiModal/inst/doc/CITEseq.html#3_CITE-seq_dataset)
		- [x] Remove all of the `file.path("..", "data", ...)` calls
		- [ ] Remove all of the `piggyback` uploads
		- [x] Comment out all of the `saveRDS()` calls (or set `eval = FALSE`)
		- [ ] Perhaps exclude the large data files (e.g. the processed or the annotated Seurat object)?
	- [ ] Data Specifics
		- [ ] TENxPBMCData
			- [x] Read it in
			- [x] Properly convert to Seurat from SingleCellExperiment
				- [x] Check the "Logcounts not available for CITEseq" issue
				- [x] Deal with DelayedAssay format which is stopping the conversion
				- [ ] Add metadata from `rowData` and `colData`
			- [ ] Compare the MCIA results from using the SCE format vs. Seurat's format
			- [ ] Show how to read in 10x data using [DropletUtils](https://bioconductor.org/packages/3.16/data/experiment/vignettes/DropletTestFiles/inst/doc/motivation.html)?
			- [ ] Deal with `TENxPBMCData` package (add to DESCRIPTION or comment out)
			- [x] Somehow show the example printout without needing to have the package installed
		- [x] 10x Genomics
			- [x] Show how to download and extract the data via bash from 10x
			- [x] Load in the needed files
		- [ ] Repository
			- [x] Pull the data using `piggyback`
			- [ ] Find a way to auto-update the tag option so it's the latest version
			- [x] Load in the data successfully with `load()`
			- [x] Use `file.path` (or something similar) throughout
		- [ ] Seurat
			- [x] Show how to convert the data to Seurat form
			- [x] Save and load the Seurat objects?
		- [ ] For MCIA
			- [x] Show how the _data_blocks_sc.RDA_ file was created
			- [x] Explain what the data format needs to be for MCIA to work
			- [ ] Make sure that it is in the proper format for MCIA
				- [ ] Add in the "use of a suffix at the end of each variable name"?
				- [x] Transpose the rows and columns?
	- [ ] Single cell analysis with Seurat
		- [x] Set the right dimensions for all of the figures
		- [x] Improve formatting (project name, barcodes, etc.)
		- [x] Set proper QC cut-offs
		- [x] Work in the ADT data
		- [x] Finish annotating the GEX data
		- [x] Change the UMAP colors
		- [x] Include the ADT in the dot plot
		- [x] Test the structure of the generated metadata
		- [x] Write the annotations to a csv file
		- [x] Add an example of checking annotations
		- [ ] Properly cite the methods/code
		- [ ] Fix "## Warning: Cannot find identity NA"
	- [ ] MCIA
		- [x] **Get an initial pass of the decomposition running**
			- [x] `preproc_method = "none"`
			- [x] `preproc_method = "colprofile"`
		- [x] **Generate some preliminary plots**
		- [x] Run with metadata
		- [x] Try increasing the tolerance e.g. to `tol = 1e-9` instead
		- [x] Apply the annotations to Anna's Global Factor Plot
		- [x] Test how long it takes the decomposition to run
		- [x] Save the proper object (4193 rows instead of 5247 rows)
		- [x] Rerun with the proper object
			- [ ] Check the order of the cells
			- [x] Make sure the metadata is all one-to-one with the data
			- [ ] Double check that the metadata rows are being aligned properly with the input data
		- [ ] "block-level embedding of the mrna alone **does** give clusters, which we should expect.  We don't currently have an option to just plot one or another block, but it may be worth exploring."
		- [ ] Check why the ADT data is being so heavily weighted (`block_weights_heatmap`)
		- [ ] See what the results look like with just one data type (should resemble PCA)
		- [x] Check the new pre-processing method
		- [x] Check the top features
		- [x] Deal with the heavy tailed distributions
		- [ ] Alphabetize the cell types in the projection plot
		- [ ] Match the Seurat colors?
		- [ ] Add plots from vignette 1 e.g. the scree plots of top features
	- [x] Anna's suggestions:
		- [x] log-transform the data like Anna did (to get better cluster definitions)
			- [ ] Show the histograms?
		- [x] Plot using the eigenvalue scree plot e.g. `global_scores_eigenvalues_plot(mcia_results_sc)`
		- [x] Use the `largest_sv` option for block preprocessing
- [ ] Double check `get_colors`
  - [ ] Switch to using [`setNames`](https://www.r-bloggers.com/2020/03/how-to-standardize-group-colors-in-data-visualizations-in-r/)?
- [ ] Try making a release notes file
  - [x] Link to an explanation of versioning in the wiki
- [ ] Experiment with where the legend plots in the figures?
- [ ] Check if committing images is a good idea
- [ ] Fix little issues from the `BiocCheck$notes` section e.g. adding line break, seq_along

### All
- [ ] Merge code-development into master?
- [ ] Discuss having unit tests
- [ ] Ask lab members to test out the package (tutorials or on some data if possible)
- [ ] Check for consistent language across the vignettes
  - [ ] Add links to mentioned sections in vignettes with `[section name]`
- [ ] Make sure all comments are cleaned up
	- [x] "## Should make into a function" in vignette 1
	- [ ] \<!-- Temporarily comment out pathway analysis -->
- [ ] Thoroughly implement R Code and Best Practices
  - [x] `<-` instead of `=`
  - [x] " instead of '
  - [ ] Proper file paths e.g. with `file.path` or `here::here()`
  - [ ] Named code chunks (make sure to use `-` instead of spaces)
  - [x] Code formatting e.g. spaces around `=`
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
- [ ] Convert package to Bioconductor format (Notes in Development Notes page)
  - [ ] Submit a git issue to https://github.com/Bioconductor/Contributions
- [ ] Write bioinformatics note
  - [ ] Include how we show how to deal with single cell data
- [ ] Make a logo
- [ ] Check for color blindness
- [x] Change metadata_NCI60 to dataframe format 








