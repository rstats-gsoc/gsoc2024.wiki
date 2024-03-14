## Background

In support of reproducible research, Sweave stands as a package within R designed to generate LaTeX/PDF documents containing executable code snippets. Serving as the precursor to Rmarkdown, Sweave was instrumental in crafting vignettes and research papers for the Journal of Statistical Software (JSS).The proposal here aims to expand the [texor](https://github.com/Abhi-1U/texor) package by incorporating features to convert Sweave (.Rnw) files into Rmarkdown effectively, while preserving the integrity of executable code segments.

## Related work

Over the past two years of Google Summer of Code (GSoC), significant efforts have been made to convert LaTeX-based R-journal articles into Rmarkdown and then HTML. The [texor](https://github.com/Abhi-1U/texor) package offers numerous functions and tools dedicated to transitioning LaTeX articles into markdown/Rmarkdown format.

Progress within the Bioconductor community has been seen, courtesy of Outreachy interns who have engaged in a similar project. However, it's worth noting that their efforts have limitations in terms of the extent of automation and the utilization of pandoc. Refer [Here](https://bioconductor.github.io/sweave2rmd/articles/contribute.html) and [Rnw2Rmd](https://github.com/Bioconductor/Rnw2Rmd) .

## Details of your coding project

During the project period there are several specific goals that we aim to achieve.

1. Develop a custom pandoc reader in Lua or use another suitable alternative, to convert the initial Sweave file CodeChunks while preserving sweave parameters enclosed in `<<..>>=` to Rmarkdown CodeChunks.

2. Integrate the conversion workflow in texor package.

3. Enhance and optimize the existing functions and methods in the texor package.

4. Thoroughly test and document the entire conversion process.

As a contributor, you have the flexibility to propose and contribute any changes or additional features you find valuable to the project.

## Expected impact

This project holds the potential to greatly assist numerous R packages that currently utilize Sweave-based vignettes by facilitating their migration to Rmarkdown. Additionally, it could prove valuable to journals like JSS and other publications that heavily rely on Sweave submissions.

## Mentors

- EVALUATING MENTOR: Heather Turner <heather.turner@r-project.org> is a past editor of the R Journal, who contributed to its infrastructure during her time on the editorial board. She is author of several CRAN packages, notably the statistical modelling packages gnm, BradleyTerry2 and PlackettLuce. She has successfully mentored GSoC projects in 2021,2022 and 2023.
- Abhishek Ulayil <abhishek.ulayil.m@gmail.com> has been an active Google Summer of Code (GSoC) contributor for the past two years, during which he has successfully published R packages such as texor and rebib. These packages serve as valuable tools, offering functionality for the conversion of LaTeX articles to Rmarkdown.
- Dianne Cook <dicook@monash.edu> is a past editor of the R Journal. She is co-author of numerous R packages including rjtools, tourr, Gally, brolgar, woylier, ferrn. Some of these packages were originally developed aa GSoC projects.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.


- Easy: Try out conversions of supplementary materials from [here](https://github.com/Abhi-1U/texor-rjarticle/tree/master/supplement) following these [instructions](https://github.com/Abhi-1U/texor-rjarticle/blob/master/supplement/code-env/README.md). Compare the PDF and HTML versions side by side and understand the conversion process of the LaTeX articles. Include the generated Rmd file as the outcome of the test.

- Medium: Write a Custom Pandoc Reader in Lua to just extract code chunks from sweave files and treat them as CodeBlocks. You can clone some example sweave files from [here](https://github.com/yihui/knitr-examples/tree/master).

- Hard: Write a R script/function to encapsulate the process in the Medium test and generate a markdown file.
 
 Refer : [Sweave usage](https://bookdown.org/kochiuyu/Technical-Analysis-with-R/sweave-r-code-in-latex.html), [Custom Reader reference](https://pandoc.org/custom-readers.html) and [Lpeg reference](https://www.inf.puc-rio.br/~roberto/lpeg/).

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
