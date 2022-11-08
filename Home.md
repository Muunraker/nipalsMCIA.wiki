Welcome to the nipalsMCIA wiki! On this page we have the tasks but please visit **Development Instructions** for codes that are important for development of our package.

Last Modification: *10/24/2022 @ 4:08pm (UTC) - 9:08am (PT) - 12:08pm (ET)*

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
- [ ] Test out the inclusion of single-cell data (from various sources)
- [ ] Show how to pull and process sc data
  - [ ] TENxPBMCData
  - [ ] 10x Genomics
  - [ ] Seurat
  - [ ] Other
- [ ] Check the "Logcounts not available for CITEseq" issue
- [ ] Finish annotating the GEX data
- [ ] Apply the annotations to Anna's Global Factor Plot
- [ ] Double check get_colors

All
- [ ] Discuss having unit tests
- [ ] Ask lab members to test out the package
- [ ] Update the `inst/CITATION` file
- [ ] Update the NEWS file
- [ ] Convert package to Bioconductor format (Notes in Development Notes page)
  - [ ] Thoroughly implement R Code and Best Practices
  - [ ] Ensure parameter names are consistent across functions
  - [ ] Submit a git issue to https://github.com/Bioconductor/Contributions
- [ ] Write bioinformatics note
- [ ] Make a logo
- [x] Change metadata_NCI60 to dataframe format 








