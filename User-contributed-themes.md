## Using a theme

There are two basic ways to use a theme,
```r
library(ggplot2)
p <- ggplot(mtcars, aes(wt, mpg)) + geom_point()
p # default (grey) theme

p + theme_bw() 
## or, for all subsequent plots
theme_set(theme_bw())
p
```
The only argument to a theme function is the base_size, which is the text size of labels and titles.

## Creating a new theme for ggplot2

A theme is a list of options (opts()), the full list and its default values can be viewed by typing in the console,

```r
library(ggplot2)
theme_bw
```
One can copy this definition, modify it, and assign it to a new theme,

```r
my.theme <- function(base_size = 12){
 modifyList(theme_bw(base_size), list(axis.ticks.length = unit(0.1,"line")))
}
```


## Sharing a theme

The [[ggExtra]] package contains a few themes, do not hesitate to add others to share with the ggplot2 community.