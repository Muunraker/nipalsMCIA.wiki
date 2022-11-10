# Package Re-installation 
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
6) To test in the vignette, you have one of several options:
  - A) Run `devtools::load_all()` within the vignette
  - B) Re-install the package using `devtools::install()`
  - C) Run `devtools::build_rmd()` to build the file

<!--7) Run `devtools::build_vignettes()` to rebuild the vignettes
7) Run `bioc check` / `r build check` and report errors-->


# Releases

[Managing releases in a repository - GitHub Docs](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)


# Uploading and Downloading Large Files to/from GitHub
This has always been really tricky but luckily R has our (piggy)backs with `piggyback` https://docs.ropensci.org/piggyback/articles/intro.html. Here are the instructions to download data from the repository: 

**Install piggyback**
```
install.packages("piggyback")
```

**Download the single-cell data into the data folder**  
You must specify a release/tag, as of right now we are on release/tag v0.0.1 and you can see more about this release over at: https://github.com/Muunraker/nipalsMCIA/releases/tag/v0.0.1
```
library(piggyback)

# run this command without file to pull all of the data
pb_download(file = "data_blocks_sc.Rda", 
            repo = "Muunraker/nipalsMCIA", 
            tag = "v0.0.1", 
            dest = 'data')
```

**How to upload data in the first place**  
Start by creating a GitHub token (keep it secret) and you can click on the link below to create it (or use one you have previously made).
When creating this specific token you can use the default settings. The following link sets up the basic settings for use with piggyback: https://github.com/settings/tokens/new?scopes=repo,gist&description=R:GITHUB_PAT
```
# default
Sys.setenv(GITHUB_PAT="<copy/paste token here>")

# recommended (https://usethis.r-lib.org/articles/git-credentials.html#practical-instructions)
gitcreds::gitcreds_set()

library(piggyback)

# making a new release (when one is not present)
pb_new_release("Muunraker/nipalsMCIA", "v0.0.1")

# upload the data
pb_upload(file = "data/data_blocks_sc.Rda", 
          repo = "Muunraker/nipalsMCIA", 
          tag = "v0.0.1")
```
Note: re-running this code will simply replace the old file so there's no need to create a new release/tag every time. 

For more information, especially on uploading multiple files at the same time, check out: https://docs.ropensci.org/piggyback/articles/intro.html

# Uploading to Bioconductor  
Although it is thoroughly covered here: https://bioconductor.org/developers/package-guidelines/, I just want to understand things we may be missing ourselves. 
- Code & Steps to Check our Build:
  - Our package must successfully complete R CMD build and R CMD check without ERRORs or WARNINGs, but it must also pass a bunch of other requirements intended to make sure that your code is well documented and that it will integrate well into the rest of the project. These other requirements are checked using `BiocCheck`. Note: You must run `R CMD check` first. Pasting the code below for convenience, everything must be run from within the root nipalsMCIA directory. 
   
    **Run within the console or R session**
    ```
    # console version
    R CMD check .
    ```

    ```
    # R session version
    devtools::check()
    ```
   
    _Note: For a full list of what `R CMD check` does, check out: https://r-pkgs.org/check.html#introduction_

    **Run within R**
    Note: using capture.output to save the output to file
    ```    
    library(BiocCheck)
    capture.output(BiocCheck('.'), "biocCheck.txt")  
    ```
    Source: http://bioconductor.org/developers/how-to/buildingPackagesForBioc/#:~:text=Back%20to%20top%20%5D-,bioccheck,-If%20you%20look 
  - Unit tests are highly recommended
  - Write a citation file (must be created in `inst/CITATION` and check it with `readCitationFile("inst/CITATION")`
  - Best Practices: https://bioconductor.org/developers/package-guidelines/#:~:text=9.%20r%20code%20and%20best%20practices
- Other Resources
  - **Bioconductor Package Submissions** - https://contributions.bioconductor.org/bioconductor-package-submissions.html
  - **Starting the Submission Process** - https://github.com/Bioconductor/Contributions
  - Version Numbering - https://contributions.bioconductor.org/versionnum.html
  - We have to first upload to the development section of Bioconductor: https://bioconductor.org/packages/devel/BiocViews.html#___Software
  - Step by step tutorial using RStudio as written by Bioconductor: http://bioconductor.org/developers/how-to/buildingPackagesForBioc/
  - Detail developer information: http://bioconductor.org/developers/
  - Bioconductor Packages: Development, Maintenance, and Peer Review - https://contributions.bioconductor.org/package-maintenance.html#package-maintenance
  - Querying Web Resources - Helpful when you absolutely need to use online data - https://contributions.bioconductor.org/querying-web-resources.html
  - Caching of files might be important in particular cases - BiocFileCache - https://bioconductor.org/packages/release/bioc/html/BiocFileCache.html