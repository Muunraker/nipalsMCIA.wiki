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


## Task List

- [ ] Fix coloring
- [ ] Ensure parameter names are consistent across functions
- [ ] Finish the Math tutorial
- [ ] Finish the Bioinformatics Tutorial
- [ ] Make sure eigenvalues add up to one
- [ ] Stitch together vignette 1
- [ ] Replace coloring with color_col
