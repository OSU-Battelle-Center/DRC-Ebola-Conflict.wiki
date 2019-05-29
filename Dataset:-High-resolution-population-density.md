# High resolution population density for the DRC, Rwanda, Burundi and Uganda.

![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/population.png)

**Host:** Facebook/Columbia University’s Center for International Earth Science Information Network

**Data Link:** [https://data.humdata.org/dataset/highresolutionpopulationdensitymaps-cod](https://data.humdata.org/dataset/highresolutionpopulationdensitymaps-cod)

**Local Copy (geoJson):** [https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/tree/master/Data/population](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/tree/master/Data/population)

**Mapbox MapID:** `mapbox://osu-battelle-center.d5afbhtv` <br/>
NOTE: While the data for this exists in the GitHub project, the data loaded through the map is through a Mapbox Tileset.

**Description:** The population of the Democratic Republic of the Congo, Uganda, Burundi and Rwanda, allocated to 1 arcsecond blocks. This refines CIESIN’s Gridded Population of the World project, using machine learning models on high-resolution worldwide Digital Globe satellite imagery. For more information, visit: https://ai.facebook.com/blog/mapping-the-world-to-help-aid-workers-with-weakly-semi-supervised-learning

**Notes:** 
1. Polygonize geotiff files in QGIS using GDAL "raster to vector" algorithm.
2. Convert geotiff files to mbtiles using Mapbox's [tippecanoe](https://github.com/mapbox/tippecanoe) tool in the command line, creating a single layer from the four country datasets.