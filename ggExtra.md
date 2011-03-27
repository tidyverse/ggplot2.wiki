The ggplot-add-ons project currently contains one package, ggExtra, with a few themes and functions. Its purpose is to provide,

*  a collection of [[user-contributed themes]] for ggplot2

* experimental geoms and scales that do not have the level of polish of the main ggplot2 package and/or are of very specific application.

* Some helping functions are provided in the gridExtra package (a required dependency), such as wrappers around grid.layout, etc.

The binaries of the package are [[here|http://r-forge.r-project.org/projects/ggplot-add-ons/]], for subversion access you'll need to join the [[googlecode project|http://code.google.com/p/ggextra/]]. To install it, run,
```r
install.packages("ggExtra", repos="http://R-Forge.R-project.org")
library(ggExtra)
?ggExtra
```

 Note that the [[gridExtra|http://code.google.com/p/gridextra/]] and [[dichromat|http://cran.r-project.org/web/packages/dichromat/index.html]] packages are a required dependencies.