# R

R tips and tricks

### General

* **View all commands in a package**: `lsf.str("package:dplyr")`
* **View all objects in a package**: `ls("package:dplyr")`
* **Loading with lapply**: needs the `.GlobalEnv` var (`lapply(dir("path/", full.names = TRUE), load, .GlobalEnv)`) 

### Graphs

* **The R graph gallery**: https://www.r-graph-gallery.com

* **ggplot2 extensions**: http://www.ggplot2-exts.org/gallery/

* **Cowplot package**: https://cran.r-project.org/web/packages/cowplot/vignettes/introduction.html
*TO READ* 

* **Violin plots**: http://www.sthda.com/french/wiki/ggplot2-violin-plot-guide-de-demarrage-rapide-logiciel-r-et-visualisation-de-donnees

* **Heatmaps**: they combine a clustering and a plotting function. Both can be adapted separately more or less easily. A good explanation unmingling both functions: http://stanstrup.github.io/heatmaps.html

### Functions

* **Don't** define a function like this: `function(x, T, f=f)` - recursive default argument reference will occur
### Courses

* **An Introduction to Statistical and Data Sciences via R**: https://moderndive.com

* **R for Datascience** (book tutorial for tidyverse): https://r4ds.had.co.nz
   * *Solutions to the exercises*: https://jrnold.github.io/r4ds-exercise-solutions/

### Vectors

* To check for duplicate elements: `duplicated` (works also for dataframes)

### Dataframes

* To convert rownames into first column, use package `data.frame`: `setDT(df, keep.rownames = TRUE)[]`

### Lists

* To concatenate, use `c(list1, list2)`. `list(list1, list2)` creates a weird multiple times crossed object.

* To make a matrix from list `a` of vectors, use `do.call(rbind, a)`.

### Tibbles 

* To extract lists from tibble: https://stackoverflow.com/questions/40011317/split-into-multiple-subset-of-dataframes-with-dplyrgroup-by