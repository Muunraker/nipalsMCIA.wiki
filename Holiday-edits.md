### 12-27-22

* Updated `predict_gs.R` to include new preprocessing methods for the test data.  In case issue, older version is in `tests/predict_gs_old.R`  
* Moved Vignette 4 to /tests directory since not actually a vignette
* Want to move these out of /tests and into an archive or something of the sort.
* Added 'KernSmooth' as suggested package in Description since Vignette 2 did not build in `devtools::check()`, which ended being a warning (even though it built in `devtools::build_vignettes()`.  This is a known bug, see [https://github.com/florianhartig/DHARMa/issues/132].  I had to do the same thing for the package ['survival',...] - this all occurred when the check process was trying to load the Seurat library in Vignette 2.

Next steps:
* Run CMD check, biocCheck -> report results
* Test out some of the new functionality.
* Where is pathway analysis?


