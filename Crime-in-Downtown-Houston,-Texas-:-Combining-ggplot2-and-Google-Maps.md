**Introduction**

The current work details some new methods for the visualization of spatial data in R using ggplot2 and applies the new methods to the analysis of violent crimes in downtown Houston, Texas.  In particular, this article combines the power of ggplot2 and Google Maps to provide a nice exploratory analysis of hotspots of criminal activity in and around downtown Houston.


**Data**

Crime data were compiled from the Houston Police Department's website at [[http://www.houstontx.gov/police/cs/stats2.htm]] as far back as June of 2009.  The data were lightly cleaned, aggregated using the plyr package, and geocoded using Google Maps (to the center of the block, e.g., 6150 Main St.); the full data set used is available on my website at [[https://sites.google.com/site/davidkahle/online-resources/ggplot2-2010-case-study]].  The analysis performed only concerns data from January 1, 2010 through August 31, 2010 on the violent crimes of aggravated assault, robbery, rape and murder.  Note that while some effort was made to try to ensure the quality of the data, the data were only leisurely cleaned for my personal interest, so the data set may still contain errors.  


**Methods**

The tile geom in ggplot2 is a flexible tool which can be used to plot raster images using the ggplot2 engine.  The main idea is to load an image into R using the read.jpeg function in the ReadImages package (say), convert the array of rgb colors to a matrix of hexadecimal strings, and reshape the matrix into a rectangular data frame with one column for the pixel row index, one column for the pixel column index, and then a last column for the pixel fill color.  Using this data frame, images can then be plotted by combining the tile geom with scale_fill_identity.  This is precisely what the ggimage function does.  A graphic demonstrating how the ggimage command works is provided below on the artwork of Garrett Grolemund; the final step of the ggimage function simply removes the axes and margins.

NB – Making tiled images is very intensive because there are many tiles to plot.  For this reason I prefer saving the plots by taking screenshots and then simply cropping out what I want.  This way I can be sure to get exactly the image I see on the screen.

[[/Users/dkahle/Documents/Rice University/ggplot2 Competition/gghadley.png]]

Using the tile geom in this way can be used for static maps as well.  The primary function used for this task is the ggooglemap function, which can be thought of as sophisticated wrapper for the GetMap function from Markus Loecher's RgoogleMaps package tailored for use with ggplot2.  Specifically, the function grabs a static map of a given type (satellite, road, etc.) from Google Maps in a convenient way, references each pixel of the image geographically, and returns a data frame containing variables lon, lat, and fill corresponding to the longitude/latitude of each pixel and the fill color in hexadecimal.  The result is a data frame which can be used to make a tile layer depicting the Google Map of the desired area upon which one can use the full range of ggplot2 features – all aesthetics and geoms save the fill, which has already been used for the map layer.  As we see with the weather map below, even the fill aesthetic can be used if the scales are trained separately. 

NB – To use the ggooglemap function for yourself, you must obtain a Google Maps API key.  You can get an API key free of charge from [[http://code.google.com/apis/maps/signup.html]]. 


**Discussion**

In this work we are interested in determining areas with relatively high levels of violent criminal activity in and around downtown Houston.  To this end, we restrict ourselves exclusively to the violent crimes of aggravated assault, robbery, rape, and murder.  As a spatial reference point, we consider downtown to be the area immediately surrounding city hall (which can be geocoded with Google Earth).

The first step is to grab and plot the map which best represents the geographical extent of interest.  This extent is portrayed in the figure below using the methods described above.  It is this area we consider to be downtown Houston in this article.

[[/Users/dkahle/Documents/Rice University/ggplot2 Competition/map.png]]

The stage is now set : we have the map from google maps and we have the crime data from the Houston Police Department which has been geocoded using Google Maps.  We can now combine the two in any way we want.  To begin, we use a geom_point layer to pinpoint every individual incident of violent crime in downtown Houston since the beginning of the year.  Since these crimes are provided by the Houston Police Department by city block and later geocoded to the middle of the block, a significant amount of overplotting occurs.  Thus, the points are jittered to reduce the effects of overplotting.  While we could use the alpha aesthetic for such a task, we stop short at the jittering because the alpha aesthetic diminishes the visibility of each of the points.  Since the points are being plotted on top of a fairly heterogeneous set of colored tiles, we need to enhance their visibility as much as possible.

[[/Users/dkahle/Documents/Rice University/ggplot2 Competition/point.png]]

The geom_point layer helps us to see individual incidences of violent criminal activity, but it isn't as useful as an at-a-glance description of crime downtown.  For this, a contour layer is used (disregarding crime type).

[[/Users/dkahle/Documents/Rice University/ggplot2 Competition/contour.png]]

While the “Violent Crime Density” is not very meaningful in terms of a quantity which can be readily interpreted, the plot is useful for recognizing relative hotspots, of which there appear to be three.  Each of these three correspond to locations commonly held by Houstonians to be particularly dangerous locations.  The lesser of these, near the intersection of Westheimer and Montrose, is known to have high rates of prostitution.  The next most dangerous of these, near West Gray and Main, is known to be a criminal hotspot because of a Greyhound Lines bus station located there.  The most serious hotspot however is located to the north, around the intersection of Congress and Louisiana on the north side of downtown.  This spot is less than half a mile (five blocks or so) from the county jail.  Individuals are released from the jail daily at midnight and noon and tend to loiter in the nearby area.

Contour plots can be difficult for untrained people to understand.  Fortunately, everyone is familiar with weather maps and what they mean.  Thus, making weather maps to convey areas of heightened criminal activity can be preferable to the contour plot provided above.  Unfortunately, creating good weather maps presents a range of difficulties.  Methodologically, the natural way to make a weather overlay with ggplot2 is to add another geom_tile layer and fill the tiles according to the crime density.  That being said, the fill aesthetic is already in use, so the fill scale must be trained a priori.  While it violates the basic principles of the grammar of graphics, these kinds of weather maps can be made using a combination of pre-training scales and careful alpha blending.  Like the contour plots, their precise meaning is ambiguous; however, the plot effectively highlights regions of enhanced criminal activity.  In order to diminish the visual confusion caused by the two fill scales, the weather map is inlaid with a blank map with the same weather overlay.  This inlay can then be used to more accurately understand the weather map.

[[/Users/dkahle/Documents/Rice University/ggplot2 Competition/weather.png]]

The map is by no means perfect.  For instance, regions of high activity are obscured by the overlay itself.  We can try to limit this effect by limiting the alpha value to .9 (say) instead of 1; however, the more we limit the alpha value, the less useful the weather overlay becomes, so it is important to try to strike a useful balance.


**Conclusions**

In this case study we have used the power of ggplot2 combined with the detailed spatial information of Google Maps to provide a useful analysis of violent crime hotspots in downtown Houston, Texas.    Using Google Maps in R with ggplot2 is beneficial in myriad ways.  First and foremost, it allows analysts to visualize their data on a familiar geographic scale which is kept consistent by the ggplot2 framework.  It is far easier to interpret spatial information when referenced by common landmarks than by political boundaries such as county lines or census tracts (which is oftentimes how we would view this data in R otherwise).  Second, it allows us to better understand and check spatial data from different sources.  Although not a topic in this case study, it is an easy exercise to extract data from shape files for use with the above framework, an example of which is below (code not provided).  Third, it allows the analyst to make graphics which are must more readily interpretable by third parties.    Finally, it just looks good.

[[/Users/dkahle/Documents/Rice University/ggplot2 Competition/zips.png]]

One last point might be helpful.  In making these kinds of plots, one might tempted to use the map raster file itself as a background.  This method can be used to make map plots much more quickly than the methods described above.  However, the method has one very significant disadvantage which, if not handled properly, can destroy the entire purpose of using the map.  Specifically, by forcing the map image to be the background of the plot, the user bypasses the spatial referencing system dictated by the x and y-axes scales which are used to ensure consistency in spatial referencing.  If one specifies a background image, ggplot2 doesn't care whether the background image is a picture of Mickey Mouse or a Google Map – whatever it is it will use it to fill the plot panel.  Moreover, the image will be stretched to fill the the panel window regardless of its shape, completely disregarding the native dimensions of the map, and nullifying its use.  Thus, while this difficulty can likely be overcome, the methods described above fit in more naturally with the ggplot2 framework.


**Acknowledgements**

I would like to thank Markus Loecher of Sense Networks and Hadley Wickham of Rice University each for a series of emails over a year ago which helped me to understand how the RgoogleMaps package works and the independent training of scales used to make the weather maps possible (respectively).  While the scale trick (i.e., rigging two different fill scales a priori and then forcing them onto the plot) completely violates the grammar, it is nevertheless very useful and far superior to the geom_point based alternative I had been using.