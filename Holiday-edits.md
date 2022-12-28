### 12-27-22

* `predict_gs_v2.R` -> updated `predict_gs.R` to include new preprocessing methods for the test data.  @max, can you check it looks good to you (l. 78-82 esp.)?  It works in Vignette 4.  We can replace then predict_gs with predict_gs_v2
* Moved Vignette 4 to /tests directory since not actually a vignette
* `devtools::check_vignettes()` now succesfull.

Next steps:
* Run CMD check, biocCheck -> report results
* Test out some of the new functionality.
* Where is pathway analysis?


