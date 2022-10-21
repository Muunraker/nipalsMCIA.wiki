Welcome to the nipalsMCIA wiki!

## Development Instructions
1) Update functions
2) Run devtools::load_all()
3) Update the DESCRIPTION file as you add new third-party packages
3) Test function
4) Re-oxygenize using:

  ```
   library(roxygen2)
   roxygenize()
  ```
5) To test in the vignette, you have one of two options:
  - A) Run devtools::load_all() within the vignette
  - B) Re-install the package using `devtools::install()`

6) Run bioc check / r build check and report errors




## Task List

Joaquin
- [ ] Fix coloring
- [ ] Replace coloring with color_col
- [ ] Replace color_func with color_pal
- [ ] Ensure parameter names are consistent across functions
- [ ] Finish the Bioinformatics Tutorial
- [ ] Make sure eigenvalues add up to one
- [ ] Stitch together vignette 1
- [ ] @Edel Upload single-cell data

Max & Anna
- [ ] Finish the Math tutorial
- [ ] Normalize eigenvalues by contribution to variance (block level processing)
- [ ] Add different types of block-level preprocessing (Main included in <paper> - divide by the number of columns, etc)
- [ ] Convert package to Bioconductor format 
- [ ] @Max - Take another pass at math of vignette 1
- [ ] Change metadata_NCI60 to dataframe format 
- [ ] Change block normalizing to variance not standard deviation (?) - Currently dividing by the stdev [sqrt(total variance)]
- [ ] Largest eigenvalue from result of NIPALS? - reduce the number of calculations by removing svds and using <Max description> - speedup







