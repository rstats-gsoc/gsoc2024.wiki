## Background

AI narration solutions are sophisticated enough to be viable for audiobook creation. This project would create a quarto extension which would do the following:

- interface with text-to-speech APIs to generate audio files from quarto files (this will require breaking the text up into chunks that are small enough to fit within API limits)
- link the audio files into the compiled HTML page using a quarto/pandoc filter
- generate an audiobook playlist format suitable for download

## Related work

The R [openai](https://cran.r-project.org/web/packages/openai/index.html) package provides a way to interface with the OpenAI TTS endpoint, but does not facilitate quarto integration. 

We are not aware of any comprehensive solutions for automatically generating an audiobook using pandoc. This functionality is fairly new, and most audiobook generation services exist behind steep paywalls and assume static text, rather than the dynamic and frequently updated content of many quarto books. 

## Details of your coding project

During the coding period, a contributor will:

- develop a quarto extension with the following functionality:
    - Using quarto markdown files, generate mp3 files using a TTS API
    - modify the quarto markdown files or pandoc generated HTML files in order to link the mp3 files into the page    
(this functionality doesn't need to be implemented from scratch if something like [gitbook audio](https://classic.yarnpkg.com/en/package/gitbook-plugin-mp3-player) will work)
    - provide markup modifications to indicate the presence of built-in accessible content

- document the quarto extension with a README, vignette, and usage examples
- provide tests and error handling which will identify where in the pipeline the process fails, if it does so, to facilitate debugging of this admittedly somewhat complex pipeline.  

- (stretch goal) leverage quarto's cache system or git to identify when chunks need to be re-generated in order to be more efficient with API calls/resources

## Expected impact

This project will make quarto-generated products more accessible not only for vision impaired individuals but for people who prefer to ingest content via audio. It will also provide features that will set quarto apart from other ebook-generation platforms. 

## Mentors

MENTORS: fill in this part. each project needs 2 mentors. One should
be an expert R programmer with previous package development
experience, and the other can be a domain expert in some other field
or application area (optimization, bioinformatics, machine learning,
data viz, etc). Ideally one of the two mentors should have previous
experience with GSOC (either as a contributor or mentor). Please provide
contact info for each mentor, along with qualifications.

IMPORTANT: you MUST write "EVALUATING" for one mentor, who will be
required to do the three evaluations of the contributor during the
summer. In previous years we have had issues with mentors who do not
fill in evaluations, and when this happens R project is penalized
(money is taken away), although contributors are not penalized (contributors
are passed by default if no mentor eval is submitted). Therefore one
mentor must take responsibility for doing the evaluations, and you
must indicate that here, and your contributor must indicate that as well
in the application. If it is not clear which mentor will be the
EVALUATING mentor then your project will not be accepted. Example:

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Susan Vanderplas <svanderplas2@unl.edu> is a seasoned R-project GSOC mentor and former R-project GSOC participant who has written several niche R packages and contributed to more well-known R packages including `animint`, `ggpcp`, `youdrawitR`, `x3ptools`, and `bulletxtrctr`. 

- Heike Hofmann <hofmann@iastate.edu> is an R-project GSOC mentor for projects including `ggpcp` and `youdrawitR`. 


## Tests
-- UNDER CONSTRUCTION --

Contributors, please do one or more of the following tests before
contacting the mentors above.

MENTORS: write several tests that potential contributors can do to
demonstrate their capabilities for this particular project.  Ask some
hard questions that will give you insight about how the contributors write
code to solve problems. You'll see that the harder the questions that
you ask, the easier it will be for you to choose between the contributors
that apply for your project!  Please modify the suggestions below to
make them specific for your project.

- Easy: something that any useR should be able to do, e.g. download
  some existing package listed in the Related Work, and run it on some
  example data.
- Medium: something a bit more complicated. You can encourage contributors
  to write a script or some functions that show their R coding
  abilities.
- Hard: Can the contributor write a package with Rd files, tests, and
  vignettes? If your package interfaces with non-R code, can the
  contributor write in that other language?

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
