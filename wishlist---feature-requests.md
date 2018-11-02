# Note: The ggplot2 wiki is no longer maintained, please use the [ggplot2 website](https://ggplot2.tidyverse.org) instead!

On this page are listed some wish-lists for ggplot2.

## New geoms

- ~~using rasterGrob as an alternative to geom_tile for regular colormaps~~ _Now implemented in 0.9.0_

- using a custom grob function that draws a shape with color, fill, size arguments (think Chernoff faces, or TeachingDemos::my.symbols())

- horizontal versions of all geoms which are not not x/y symmetric: geom_area, [geom_bar](http://groups.google.com/group/ggplot2/browse_frm/thread/583fcfdced24b483/8e729889f97712b3?tvc=1#8e729889f97712b3), geom_boxplot, geom_crossbar, geom_density, geom_freqpoly, geom_histogram, [geom_pointrange](http://code.google.com/p/ggextra/source/browse/trunk/R/geom_hpointrange.r), [geom_linerange](http://code.google.com/p/ggextra/source/browse/trunk/R/geom_hlinerange.r), geom_quantile, geom_ribbon, and geom_smooth.

- ~~geom_dotplot (Cleveland).  The current hack with geom_point just doesn't cut it.~~ _First implementation in 0.9.0_

- using Delaunay or Voronoi tesselations to display 2D colormaps of irregular data (see latticeExtra::panel.levelplot.voronoi; packages deldir, Triangle)

- geom_brokenpath that plays the role of type="b" in base graphics (a la `gridExtra::barbedGrob`). In addition, new stat functions that perform the following tasks: [cut a path in equispaced segments](http://stackoverflow.com/questions/6893959/r-how-do-i-draw-a-line-with-multiple-arrows-in-it/6904434#6904434), [add zero-crossing points to shade positive/negative areas](http://stackoverflow.com/questions/9973381/shading-an-area-between-geom-line-and-the-x-axis/9974544#9974544)

## General infrastructure

- should themes affect the default colour and fill scales? (e.g. a black and white theme could set the default scales to grey)

- allow layers to define their own mapping: instead of a generic scale_colour() that applies to all layers, you could have multiple colour scales (or others) in the same plot, each with its own legend.

- ~~a new kind of geom limited to the use with annotate(), for grobs that are not meant to be mapped to x, y, size, etc. (examples: image annotation, table annotation, etc.)~~ Now _annotation_custom_, _annotation_raster_ and _annotation_map_ in 0.9.0.

- specification of the panel sizes in absolute units, so as to allow alignment between different plots using grid

- Allowing a range to be specified on an axis, as kludged together [here](http://stackoverflow.com/questions/5749181/ggplot2-axis-aesthetics) and [here](http://stackoverflow.com/questions/7001799/ggplot2-curly-braces-on-an-axis) extended in a way described [here](http://stackoverflow.com/questions/7029906/extending-ggplot2-properly/7030670#7030670).  In other words, the range would get passed as a start and end coordinate, and a geom_ would be specified elsewhere to determine whether that axis range gets drawn as a brace, box, line, etc.  An extension to the extension would be that if both x and y ranges were specified, to draw the braces on the axis and a box highlighting that area on the plot itself.

- Complete horizontal/vertical agnosticism.  Anything that can be done on the x-axis can just as easily be done on the y-axis.  This would eliminate the need for `coord_flip()` and the [headaches](https://github.com/hadley/ggplot2/issues/search?q=coord_flip) it causes. Some details of what this entails are listed in stats and geoms.

## Facets

- ability to specify independently the limits, tick marks, and labels of each panel

- ability to set only 1 limit for a scale, and allow the other to be determined by the training, possibly differently for each facet

- ability to automatically spread facets over multiple pages and specify number of facets per page (like lattice module). Eg 32 individual graphs spread over 4 pages if request rows=3 and cols=3 in proportions= 9 + 9 + 9 + 5. Presently can only do this by splitting data and using FOR loop. Easier to use lattice! 

## New stats

- stack vertically multiple spectra or time series so as to avoid overlap between individual lines

- stats that can operate on the vertical dimension, not just the horizontal one (stat_bin, stat_boxplot, stat_density, stat_quantile, stat_smooth, stat_summary)

## Visual aspect

- more options to change the x and y axis parameters independently (grid lines, tick length, etc.)
- option to show ticks as separators _between_ discrete values rather than as marker to the respective value
- provide the possibility to add labels to `stat_contour` lines

## Themes

see also https://github.com/hadley/ggplot2/wiki/Themes

## Integration with other graphic packages

- facilitate navigation to viewports and use of native units

- allow switching off clipping to move graphical elements outside the plotting region

## New plot types

- Linked micromaps
 - [mailing list discussion](http://groups.google.com/group/ggplot2/browse_thread/thread/7632d8ec078277b6/)
 - National Cancer Institute Geographic Information Systems [software](http://gis.cancer.gov/tools/micromaps/)
 - Daniel Carr, Anthony Olsen, Jean-Yves Courbois, Suzanne Pierson, D. Andrew Carr, "[Linked Micromap Plots: Named and Described](http://mason.gmu.edu/~dcarr/lib/v9n1.pdf)", _Statistical Computing & Statistical Graphics Newsletter_ 9 (1) 24-32.

## New scales

- color scale where hue, luminance/lightness, and chroma/intensity can each be mapped separately as aesthetics

## New positions

- [position_dynamic](http://stackoverflow.com/questions/6996538/dynamic-position-for-ggplot2-objects-especially-geom-text)

- deterministic `position_jitter` so that two geoms with the same set of starting points get jittered to the same locations (say a point and errorbar, or point and text)

- `position_beeswarm`, [discussed on the mailing list](http://groups.google.com/group/ggplot2/browse_thread/thread/f3081a38ddfe54b1)

- dodging in the vertical direction: [mailing list discussion](http://groups.google.com/group/ggplot2/browse_thread/thread/896a239293227116/)