# GIS Basics

## Data types

* Vector

Vector data consists of points and lines, typically with additional associated data.

1. Points.  Typically stored as a `SpatialPointsDataFrame` in R.
2. Lines: a set of connected points.  Typically stored as a `SpatialLinesDataFrame`in R.
3. Polygons: set of of connected points that form a closed loop. Typically stored as a `SpatialPolygonsDataFrame` in R.

Examples of vector data you will likely come across are occurrence points and range maps (polygons).

* Raster

Raster data consists of a rectangle composed of pixels.  Each raster has an associated number of rows, cells, pixels, and an extent and resolution.  The extent of the raster is the set of minimum and maximum x and y values describing the area that raster covers.  The resolution of the raster is the size of each pixel.

Examples of raster data you are likely to see include climate data, land cover data and remote sensing data.

## Reading data

### Shapefiles

For shapefiles, I tend to prefer the function `readOGR` in the `rgdal` package.  Another commonly used function is `readShapePoly` in the `maptools` package.  However, `readOGR`, while a bit less intuitive than `readShapePoly`, is better at handling holes in polygons and automatically detecting the coordinate reference system of your shapefile.

```{r}
install.packages("rgdal")
library(rgdal)
?readOGR
```

Here is a brief example using data for the WWF terrestrial ecoregions, available  [here](http://assets.worldwildlife.org/publications/15/files/original/official_teow.zip?1349272619&_ga=1.186549481.1146050394.1488470497)
```{r}
biome<-readOGR(dsn = "C:/Users/Brian/Desktop/Range maps/official_teow/official",layer ="wwf_terr_ecos" )

#For shapefiles, the dsn is the folder containing the shapefile components
#Note that there is no "/" at the end of the dsn
#The field layer is the filename (without the .shp or any of the other stuff)
#readOGR is a bit more confusing to use, but automatically imports the projections if they exist, making things easier

biome@proj4string #we see this is a basic wgs84 projection
```

## Plotting data

Let's say we have some occurrence points we want to plot. How do we do what?

We can use BIEN for some test data:

```{r}
install.packages(c("BIEN","maps"))
library(BIEN)
library(maps)
occurrences <- BIEN_occurrence_species("Xanthium strumarium")
map('world')
points(occurrences[3:2])

#And with only a few lines we can now see where this species is found.  Easy, right?
```
![](https://github.com/bmaitner/UA_EEB_tutorials/blob/master/Media/basic_xs_occ_plot.png)


To make things easier on ourselves, we might want to convert our points into a `SpatialPoints` format:

```{r}
#First, we need to define out coordinate reference system (CRS).  These data happen to be in WGS84, which is the most commonly used.  So, we can make an object called "crs" to store our CRS.

crs<-CRS("+proj=longlat +datum=WGS84 +no_defs +ellps=WGS84 +towgs84=0,0,0 " )

#Next, we need can convert our set of lat/long coordinates to a Spatial* object by associating them with a CRS.
#We can do this using the SpatialPoints function.
#We need to supply the function with a set of coordinates.  These coordinates should not contain NA's and the first column should be longitude, the second column latitude.  This is why we use occurrences[3:2], rather than [2:3]: latitude comes first in the occurrences object, but we need to reverse the order for the SpatialPoints function.

points <- SpatialPoints(coords = na.omit(occurrences[3:2]),proj4string = crs)

#Note that if we want to include data with the points, we need to use SpatialPointsDataFrame()

#Since we've stored our set of points as a SpatialPoints file, it now has additional data attached.
#Among this data is a bounding box attribute (points@bbox), which contains the min/max long and lat.
#We can use this bbox to set the x and y limits of our world map to zoom in on useful areas.

map('world',xlim=points@bbox[c(1,3)],ylim=points@bbox[c(2,4)],fill = T,col="grey")
points(points,col="red",pch=19,cex=.5)

```
![](https://github.com/bmaitner/UA_EEB_tutorials/blob/master/Media/xs_occurrences_colored.png)

