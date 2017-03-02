# GIS tips and tricks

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

#For shapefiles, the dsn is basically the folder containing the shapefile components
#Note that there is no "/" at the end of the dsn
#The field layer is basically the filename (without the .shp or any of the other stuff)
#readOGR is a bit more confusing to use, but automatically imports the projections if they exist, making things easier

biome@proj4string #not we see there is a basic wgs84 projection
```