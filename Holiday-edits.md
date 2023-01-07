### Holiday edits

#### Updates to vignette(s) and code
* Updated `predict_gs.R` to include new preprocessing methods for the test data.  In case issue, older version is in `tests/predict_gs_old.R` 
* Moved Vignette 4 to /tests directory since not actually a vignette
    * Want to move these out of /tests and into an archive or something of the sort.
* Added `KernSmooth` as suggested package in Description since Vignette 2 did not build in `devtools::check()`, which ended being a warning (even though it built in `devtools::build_vignettes()`).  This is a known bug, see [link](https://github.com/florianhartig/DHARMa/issues/132). 
    * I had to do the same thing for the packages (`survival`,`rpart`) - this all occurred when the check process was trying to load the Seurat library in Vignette 2.</li>

#### Checks 
* Results of `devtools::check()` show 0 errors, 0 warnings, and 5 notes. The notes are <a href="https://docs.google.com/document/d/1lqoBXiSU_edqrsUL09MzZY_LwtbDAE9tsmPbvoj5Cyg/edit?usp=sharing">here</a>.
* Results of `BiocCheck('.')` show 0 errors, 4 warnings, and 12 notes.
The notes are <a href="https://docs.google.com/document/d/1LLb_SrgUJkfvRYJldBXIVKs_kk4qPVWcRijojnxmwhM/edit?usp=sharing">here</a>.

#### Notes on Vignettes
* Joaquin
     * Is the Pathway analysis supposed to be included in Vignette 1?
     * Description of the `global_scores_heatmap()` functions should be changed.
          * Currently, it is (l. 241-242): "You may also be interested in viewing how each factor contributes to each sample..."
          * This is not accurate - `global_scores_heatmap()` visualizes the global scores (clustered) for > 2 dimensions, whereas `projection_plot()` visualizes the global scores for the first two dimensions (or, any two dimensions chosen by the user).  So, I would recommend changing the description to something like "All global factor scores for samples can be viewed using a heatmap", or something of this sort. 

* Edel: can you please log-transform the sc data like I did in the sample that I sent (log2(x+1))?  This results in more well-defined clusters.  While the current results do show the different subtypes extending in different directions, I would argue for the log-transform since we see better boundaries between the subtypes (possibly due to a reduction of influence by extreme values).
 
#### Next steps
* Test out some of the new functionality (e.g. pre-processing).
* Review submission instructions


