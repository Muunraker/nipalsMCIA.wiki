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
- [ ] Single cell
	- [ ] Test out the inclusion of single-cell data (from various sources)
		- [ ] Check the data sizes
	- [ ] Show how to pull and process sc data
		- [ ] TENxPBMCData
			- [x] Read it in
			- [ ] Convert to Seurat
			- [ ] Check the "Logcounts not available for CITEseq" issue
			- [ ] Deal with `TENxPBMCData` package (add to DESCRIPTION or comment out)
		- [ ] 10x Genomics
		- [ ] Repository
			- [ ] Pull the data using `piggyback`
			- [ ] Find a way to auto-update the tag option so it's the latest version
		- [ ] Seurat
		- [ ] Other
			- [ ] Explain what the format needs to be for MCIA to work
	- [ ] Fix code chunk evaluation and dependencies
	- [ ] Test how long it takes the decomposition to run
	- [ ] Finish annotating the GEX data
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








