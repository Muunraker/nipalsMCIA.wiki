Welcome to the nipalsMCIA wiki! On this page we have the tasks but please visit **Development Instructions** for codes that are important for development of our package.

## Development Instructions  

### Package Re-installation 
During your everyday changes to the package, you will have to deal with the following steps. 
1) Update functions
2) Run `devtools::load_all()` 
3) Test function
4) Update the DESCRIPTION file as you add new third-party packages
5) Re-oxygenize using:
  ```
   library(roxygen2)
   roxygenize()
  ```
6) To test in the vignette, you have one of two options:
  - A) Run `devtools::load_all()` within the vignette
  - B) Re-install the package using `devtools::install()`

7) Run `devtools::build_vignettes()` to rebuild the vignettes
7) Run `bioc check` / `r build check` and report errors

### Upload and Downloading Large Files to Github
This has always been really tricky but luckily R has our (piggy)backs with `piggyback` https://docs.ropensci.org/piggyback/articles/intro.html. Here are the instructions to download data from the repository: 

**Install piggyback**
```
install.packages("piggyback")
```

**Download the single-cell data into the data folder**  
You must specify a release/tag, as of right now we are on release/tag v0.0.1 and you can see more about his release over at: https://github.com/Muunraker/nipalsMCIA/releases/tag/v0.0.1
```
library(piggyback)
pb_download("data_blocks_sc.Rda", 
          repo = "Muunraker/nipalsMCIA", 
          tag = "v0.0.1", 
          dest = 'data')
```

**How to upload data in the first place**  
Start by creating a Github token (keep it secret) and you can click on the link below to create it (or use one you have previously made).
When creating this specific token you can use the default settings. The following link sets up the basic settings for use with piggyback: https://github.com/settings/tokens/new?scopes=repo,gist&description=R:GITHUB_PAT
```
Sys.setenv(GITHUB_PAT="<copy/paste token here>")

library(piggyback)

# making a new release (when one is not present)
pb_new_release("Muunraker/nipalsMCIA", "v0.0.1")

# upload the data
pb_upload("data/data_blocks_sc.Rda", 
          repo = "Muunraker/nipalsMCIA", 
          tag = "v0.0.1")
```
Note: re-running this code will simply replace the old file so there's no need to create a new release/tag every time. 

For more information, especially on uploading multiple files at the same time, check out: https://docs.ropensci.org/piggyback/articles/intro.html


## Task List

Joaquin
- [ ] Finish the Bioinformatics Tutorial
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

All
- [ ] Ensure parameter names are consistent across functions
- [ ] Change metadata_NCI60 to dataframe format 
- [ ] Convert package to Bioconductor format 








