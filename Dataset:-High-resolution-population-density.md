# High resolution population density for the DRC, Rwanda, Burundi and Uganda.

![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/population.png)

**Host:** Facebook/Columbia University’s Center for International Earth Science Information Network

**Data Link:** [https://data.humdata.org/dataset/highresolutionpopulationdensitymaps-cod](https://data.humdata.org/dataset/highresolutionpopulationdensitymaps-cod)

**Local Copy (geoJson):** [https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/tree/master/Data/population](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/tree/master/Data/population)

**Mapbox MapID:** `mapbox://osu-battelle-center.d5afbhtv` <br/>
NOTE: While the data for this exists in the GitHub project, the data loaded through the map is through a Mapbox Tileset.

**Description:** The population of the Democratic Republic of the Congo, Uganda, Burundi and Rwanda, allocated to 1 arcsecond blocks. This refines CIESIN’s Gridded Population of the World project, using machine learning models on high-resolution worldwide Digital Globe satellite imagery. For more information, visit: https://ai.facebook.com/blog/mapping-the-world-to-help-aid-workers-with-weakly-semi-supervised-learning

**Notes:** This one was tricky. Using the CSV files for the DRC, as well as Rwanda and Uganda, those were first filtered down into smaller csv files using `head` and `grep` in the command line following examples in [this blog post](https://medium.com/@presactlyalicia/filtering-csv-files-outside-of-a-spreadsheet-c65c5e99f37).  From there the [csv2geojson](https://github.com/mapbox/csv2geojson) converter is used to produce geojson versions of those files. These were each made to be under 100MB, as GitHub does not allow for larger files without additional things to install. Finally, these were merged into one .mbtiles file using this command: `cat box_*.geojson | tippecanoe -o population.mbtiles -l Population -z14 -Z0` with Mapbox's [tippecanoe](https://github.com/mapbox/tippecanoe) tool.