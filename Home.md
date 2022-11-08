Welcome to the nipalsMCIA wiki! On this page we have the tasks but please visit **Development Instructions** for codes that are important for development of our package.

Last Modification: *11/08/2022 @ 3:24pm (UTC) - 7:24am (PT) - 10:24am (ET)*

# Task List

Joaquin
- [ ] Finish the Bioinformatics Tutorial
- [ ] Explain custom colors
- [x] @Edel Upload single-cell data
- [x] Stitch together vignette 1
- [x] Fix coloring
- [x] Replace coloring with color_col
- [x] Replace color_func with color_pal

Max & Anna
- [ ] Finish the Math tutorial
- [ ] Make sure eigenvalues add up to one
- [ ] Normalize eigenvalues by contribution to variance (block level processing)
- [ ] Add different types of block-level preprocessing (Main included in <paper> - divide by the number of columns, etc)
- [ ] @Max - Take another pass at math of vignette 1
- [ ] Change block normalizing to variance not standard deviation (?) - Currently dividing by the stdev [sqrt(total variance)]
- [ ] Largest eigenvalue from result of NIPALS? - reduce the number of calculations by removing svds and using <Max description> - speedup

Anna
- [ ] Add additional description to Vignette 3

Edel
- [ ] Single cell vignette
	- [ ] Test out the inclusion of single-cell data (from various sources)
		- [ ] Check the data sizes
	- [ ] Show how to pull and process sc data
		- [ ] Read through [R Packages (2e) - 8 Data](https://r-pkgs.org/data.html)
		- [ ] Choose variable names (e.g. `data` vs. `data_sc` vs. `data_blocks_sc`)
		- [ ] Rda vs Rds objects
		- [ ] TENxPBMCData
			- [x] Read it in
			- [ ] Convert to Seurat from SingleCellExperiment
			- [ ] Check the "Logcounts not available for CITEseq" issue
			- [ ] Deal with `TENxPBMCData` package (add to DESCRIPTION or comment out)
		- [x] 10x Genomics
			- [x] Show how to download and extract the data via bash from 10x
			- [x] Load in the needed files
		- [ ] Repository
			- [x] Pull the data using `piggyback`
			- [ ] Find a way to auto-update the tag option so it's the latest version
			- [ ] Load in the data successfully with `load()`
			- [ ] Load in the data with `data(data_blocks_sc)` like `data(NCI60)`?
		- [ ] Seurat
			- [ ] Show how to convert the data to Seurat form
			- [ ] Save and load the Seurat objects?
		- [ ] Other
			- [ ] Explain what the data format needs to be for MCIA to work
		- [ ] Save the metadata as well
	- [x] Fix code chunk evaluation and dependencies
		- [x] Add `eval = TRUE` (for now) to chunks that are under active development/testing
	- [ ] Remove `eval = FALSE` from the top and `eval = TRUE` from individual chunks once everything works properly
	- [ ] Single cell analysis with Seurat
		- [ ] Set the right dimensions for all of the figures
		- [ ] Finish annotating the GEX data
		- [ ] Save and load in the objects properly here?
	- [ ] MCIA
		- [ ] Test how long it takes the decomposition to run
		- [ ] Apply the annotations to Anna's Global Factor Plot
	- [ ] Include personal code chunk for loading/installing packages?
		```
		# list (and install if needed) CRAN packages
		packages <- c()
		new_pkg <- packages[!(packages %in% installed.packages())]
		if (length(new_pkg)) {install.packages(new_pkg)}
		
		# list (and install if needed) Bioconductor packages
		packages_additional <- c()
		new_pkg_additional <- packages_additional[!(packages_additional %in% installed.packages())]
		if (length(new_pkg_additional)) {BiocManager::install(new_pkg_additional)}
		
		# load packages
		packages <- sort(append(packages, packages_additional)) # so the list of versions will be in order
		for (n in seq_along(packages)) {
		  suppressPackageStartupMessages(library(packages[n], character.only = TRUE))
		  cat(paste0(packages[n], ": ", packageVersion(packages[n]), "\n")) # print simplified package versions
		}
		```
	- [ ] Name all of the code chunks
	- [ ] Experiment with other notebook options
- [ ] Double check `get_colors`
  - [ ] Switch to using `setNames`?
- [ ] Try making a release notes file
  - [x] Link to an explanation of versioning in the wiki

All
- [ ] Merge code-development into master?
- [ ] Discuss having unit tests
- [ ] Ask lab members to test out the package
- [ ] Make sure all comments are cleaned up
	- [ ] "## Should make into a function" in vignette 1
- [ ] Thoroughly implement R Code and Best Practices
  - [ ] `<-` instead of `=`
  - [ ] " instead of '
  - [ ] Proper file paths e.g. with `file.path` or `here::here()`
  - [ ] Named code chunks
  - [ ] Code formatting e.g. spaces around `=`
  - [ ] Ensure parameter names are consistent across functions
  - [ ] Text formatting
  - [ ] Specify which packages are being used with `::`
  - [ ] Check for typos
- [ ] Update the `inst/CITATION` file
- [ ] Update the NEWS file
- [ ] Update the README
- [ ] Update DESCRIPTION
- [ ] Add a description to the GitHub page
- [ ] Convert package to Bioconductor format (Notes in Development Notes page)
  - [ ] Submit a git issue to https://github.com/Bioconductor/Contributions
- [ ] Write bioinformatics note
- [ ] Make a logo
- [x] Change metadata_NCI60 to dataframe format 








