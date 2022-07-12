# Installation instructions for the ACOM application

### Installation Option 1. Installing the app locally via `remotes::install_github()`

1. Install R (required) and RStudio (strongly recommended)

    - A guide to installing R and RStudio can be found here: <a href="https://psyteachr.github.io/reprores-v2/installingr.html" target="_blank">https://psyteachr.github.io/reprores-v2/installingr.html</a>. In this guide "R" refers to the statistical programming language and basic GUI that comes with R. RStudio refers to the application that runs R and has many additional features.


<img src="https://user-images.githubusercontent.com/46727239/178483770-c697a4b2-a2d1-477e-b5b4-29f323e12b63.png" width="700">


    - A guide to using RStudio can be found here: <a href="https://psyteachr.github.io/reprores-v2/intro.html" target="_blank">https://psyteachr.github.io/reprores-v2/intro.html</a>

    - *From this point forward, we strongly recommend using RStudio instead of the R GUI*

    - If your computer is through your university/hospital and there are restrictions on 
installing software, you may need to request administration rights for the installation process

    - If you already have R installed on your computer, we recommend making sure your R-version is > 3.6.0. You can check which R version you have installed by running `sessionInfo()` in the R console (if you're not sure which part of RStudio is the console, look here: <a href="https://psyteachr.github.io/reprores-v2/intro.html#rstudio_ide" target="_blank">https://psyteachr.github.io/reprores-v2/intro.html#rstudio_ide</a> ).  

2. Enable LaTeX and pandoc (recommended, if you would like the app to generate a PDF performance report)

    Install a LaTeX distribution: TinyTex is a lightweight LaTeX distribution and typically recommended for R and Rmarkdown (https://bookdown.org/yihui/rmarkdown-cookbook/install-latex.html). Run the following in the console in RStudio or the R GUI. 

    ```{r}
    # install.packages("rmarkdown") # Only necessary if you **are not** using RStudio. Uncomment (remove # sign) to run.
    tinytex::install_tinytex()
    ```

    *If you're using R/R GUI* (not Rstudio), you'll need to install pandoc separately to use the report function (Rstudio comes with pandoc, but R/R GUI do not). Install pandoc from https://pandoc.org/installing.html. You can check for a pandoc installation before or after installing using `rmarkdown::find_pandoc()`.


3. Download the ACOM package

    Run the following code in the console in RStudio or the R GUI:

    ```{r}
    install.packages("remotes")
    remotes::install_github("rbcavanaugh/acom")
    ```

    - If asked to install packages from source binaries, we recommended selecting 'no'.
    - If asked to update packages, we recommend selecting yes.
    - Sometimes this can cause errors. Please raise an issue in github (https://github.com/rbcavanaugh/acom/issues) if there are any problems downloading the app. Copy and paste the error into the issue. 

4. Run the app using the built in function

    ```{r}
    library(acom)
    acom::run_app()
    ```

### Option 2. Remote access to the app, run locally
    
1. Follow steps 1-3 above

2. Install packages required for the app by running the following in your console

    ```{r}
    install.packages(c('config', 'golem','shiny', 'shinyvalidate', 'catR','DT','shinyjs','tibble','tidyr','dplyr','pkgload','htmltools', 'rmarkdown','magrittr', 'knitr', readxl))
    ```

3. The app can then be run by entering the following code in the console

    ```{r}
    shiny::runGitHub("rb-cavanaugh/acom")
    ```

- If you get any errors about missing a package, install it (run `install.packages("packagename")` in the R console), restart your session, and try again*

### Troubleshooting errors

1. If you get an error saying "`Error in loadNamespace(x): there is no package called "rmarkdown'`" if means you need to install that package. For example, the following error can be resolved by running `install.packages("rmarkdown")` in the console, and then re-running `rmarkdown::find_pandoc()` and `tinytex::install_tinytex()`. Installing rmarkdown works for both commands, because tinytex is included when you install rmarkdown.

<img src="https://user-images.githubusercontent.com/46727239/178055078-22c822fc-f64e-4b8c-8ab4-dbdf2d2251ba.png" width="500">

