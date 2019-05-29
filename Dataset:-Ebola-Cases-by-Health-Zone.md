# Ebola Cases by Health Zone
![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/ebola_case_data.png)<br/>

## Part 1: Ebola Case Data per Health Zone
**Host:** [Humanitarian Data Exchange (HDX)](https://data.humdata.org/dataset/ebola-cases-and-deaths-drc-north-kivu)
 
**Data Link (CSV):** [https://docs.google.com/spreadsheets/d/e/2PACX-1vSrr9DRaC2fXzPdmOxLW-egSYtxmEp_RKoYGggt-zOKYXSx4RjPsM4EO19H7OJVX1esTtIoFvlKFWcn/pub?gid=1564028913&single=true&output=csv](https://docs.google.com/spreadsheets/d/e/2PACX-1vSrr9DRaC2fXzPdmOxLW-egSYtxmEp_RKoYGggt-zOKYXSx4RjPsM4EO19H7OJVX1esTtIoFvlKFWcn/pub?gid=1564028913&single=true&output=csv)

**Local Copy (geoJson):** [https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Data/case_data.geojson](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Data/case_data.geojson)

**Description:** This Ebola epidemic dataset contains figures on the Ebola cases and deaths in the North Kivu Ebola outbreak in the Democratic Republic of the Congo (DRC).

The data in the dataset is manually extracted from the Ebola epidemic situation reports issued by the DRC Ministry of Health.

## Part 2: Health Zone polygons
**Host:** [Humanitarian Data Exchange (HDX)](https://data.humdata.org/dataset/democratic-republic-of-congo-health-boundaries)

**Data Link (geoJson):** [https://opendata.arcgis.com/datasets/815dfe56234044f6927ffb7b1b67dee3_1.geojson](https://opendata.arcgis.com/datasets/815dfe56234044f6927ffb7b1b67dee3_1.geojson)

**Local Copy (geoJson):**

**Description:** The zip file contains Health region (adm1) and districts boundaries (adm2) for DRC in shapefile and GeoJSON format. These datasets can be found in the WHO Ebola open data platform: [https://ebolaoutbreak2018-who.opendata.arcgis.com](https://ebolaoutbreak2018-who.opendata.arcgis.com)

***

**Notes:** Data from source comes in as a CSV file, and needs to be joined with the file containing the polygons for each associated Health Zone. Steps to complete:
1. Filter the polygon GeoJSON down to only the health zones for which data exist
2. Add an object ID to the case data file that associates each health zone with its appropriate polygon ID
3. Join the case data csv to the health zone shapefile using the "join" function in QGIS