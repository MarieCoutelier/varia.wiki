# Dplyr

## Tables manipulation

*Summary*: https://mgimond.github.io/ES218/Week03a.html

*Introduction with short and nice examples* : https://blog.rstudio.com/2014/07/22/introducing-tidyr/

### `select` function

* Can be used with negative argument: `select(df, -Column1)`

### Join function 
! `join` is a `plyr` function; with `dplyr`, the join method is part of the function name (`full_joint`, `left_join`, ...)

* Cheatsheets
  * Really nice and self-explanatory graphics: https://r4ds.had.co.nz/relational-data.html
  * Examples in R: http://stat545.com/bit001_dplyr-cheatsheet.html

### `separate` and `unite` functions

Allow to separate and unite either while keeping or discarding the original column, and also to automatically discard pieces of the splitting.

### `filter` function

* Can be used to get the row with the minimal value in a column (for example after `group_by`): `filter(df.g, x == min(x))`; replaces `arrange %>% slice`, but this will keep all rows matching this criteria while slicing will keep one only

* Can take the `grepl` function to find rows matching a given pattern: `filter(df, !grepl("RTB",TrackingPixel))`

## Summaries generation

To generate statistics per group: 
```
library(dplyr)

d %>%
  group_by(Name) %>%
  summarise_at(vars(-Month), funs(mean(., na.rm=TRUE)))
```
