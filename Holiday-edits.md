
***
### 12-27-22

<ul>
<li> Updated `predict_gs.R` to include new preprocessing methods for the test data.  In case issue, older version is in `tests/predict_gs_old.R` </li> 
<li> Moved Vignette 4 to /tests directory since not actually a vignette</li>
<li> Want to move these out of /tests and into an archive or something of the sort.</li>
<li> Added 'KernSmooth' as suggested package in Description since Vignette 2 did not build in `devtools::check()`, which ended being a warning (even though it built in `devtools::build_vignettes()`.  This is a known bug, see <a href="https://github.com/florianhartig/DHARMa/issues/132">link</a>. </li>
<ul>
 <li> I had to do the same thing for the packags ('survival','rpart') - this all occurred when the check process was trying to load the Seurat library in Vignette 2.<\li>
</ul>

<li> Results of `devtools::check()` show 0 errors, 0 warnings, and 5 notes.  
The notes are <a href="https://docs.google.com/document/d/1lqoBXiSU_edqrsUL09MzZY_LwtbDAE9tsmPbvoj5Cyg/edit?usp=sharing">here</a>.

</ul>

Next steps:
* Run CMD check, biocCheck -> report results
* Test out some of the new functionality.
* Where is pathway analysis?

