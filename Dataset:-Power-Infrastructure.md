# Power Line Infrastructure
**Description:** This wiki page is for a combination of data sources that make up the High Voltage Transmission and Medium Voltage Distribution lines in the Central and Eastern regions of Africa. 

## High Voltage Power Lines
In collaboration with the [IEEE Smart Village](https://smartvillage.ieee.org/) committee, the [Remote Monitor Map](https://github.com/OhioAdam/RemoteMonitorMap) is being developed to track energy access in developing regions.
![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/smart_village_map.png)

**High Voltage Data Links (Mapbox Tilesets):** This is high-voltage power line data collected in [OpenStreetMaps](https://www.openstreetmap.org/about), and plotted as a series of [Mapbox Tilesets](https://docs.mapbox.com/help/glossary/tileset/):

| Tileset         | Layer                         | URL                                                    |
|-----------------|-------------------------------|--------------------------------------------------------|
| CapeTown-0we3zn | CapeTown-0we3zn               | https://studio.mapbox.com/tilesets/earthadam.5nrny2qd/ |
| S-0huuwi        | S-0huuwi                      | https://studio.mapbox.com/tilesets/earthadam.84r44kp4/ |
| S2-axooav       | S2-axooav                     | https://studio.mapbox.com/tilesets/earthadam.3gv94zhm/ |
| NE2-2gwtb2      | overpass-turbo.eu_export      | https://studio.mapbox.com/tilesets/earthadam.62lax4e8/ |
| W-ccemzd        | overpass-turbo.eu_export      | https://studio.mapbox.com/tilesets/earthadam.2pkoey8u/ |
| E-1v4bhs        | E-1v4bhs                      | https://studio.mapbox.com/tilesets/earthadam.0dxuwn7z/ |
| MidS-6v88ww     | overpass-turbo.eu_export      | https://studio.mapbox.com/tilesets/earthadam.7rzsgghq/ |
| South-9k41rm    | overpass-turbo.eu_exportSouth | https://studio.mapbox.com/tilesets/earthadam.0pli5fgd/ |

**Notes:** As this project progresses, a more simplified process will be used to load in the data from the [host project](https://github.com/OhioAdam/RemoteMonitorMap).

## Medium Voltage Power Lines
The [Connectivity team at Facebook](https://research.fb.com/category/connectivity/) has produced a [predictive model](https://github.com/facebookresearch/many-to-many-dijkstra) to help map global medium voltage (MV) grid infrastructure using publicly-available datasets (night time satellite imagery, roads, political boundaries, etc).
![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/medium_voltage.png)

**Host:** [EnergyData.info](https://energydata.info/dataset/medium-voltage-distribution-predictive)

**Medium Voltage Data Links (CSVs):** <br/>
DRC: [https://energydata.info/dataset/a517e25c-8ae3-44eb-817c-d843ec74d2f7/resource/88d9632a-1488-400a-a245-e6c5f90f67df/download/electrical_grid_democratic_republic_of_congo_15.csv](https://energydata.info/dataset/a517e25c-8ae3-44eb-817c-d843ec74d2f7/resource/88d9632a-1488-400a-a245-e6c5f90f67df/download/electrical_grid_democratic_republic_of_congo_15.csv)<br/>
Uganda: [https://energydata.info/dataset/a517e25c-8ae3-44eb-817c-d843ec74d2f7/resource/c6b51d1c-da33-4227-9f5b-f69ab340056e/download/electrical_grid_uganda_15.csv](https://energydata.info/dataset/a517e25c-8ae3-44eb-817c-d843ec74d2f7/resource/c6b51d1c-da33-4227-9f5b-f69ab340056e/download/electrical_grid_uganda_15.csv)<br/>
Zambia: [https://energydata.info/dataset/a517e25c-8ae3-44eb-817c-d843ec74d2f7/resource/46d8dc9d-a2f7-406c-ad73-a2668282f678/download/electrical_grid_zambia_15.csv](https://energydata.info/dataset/a517e25c-8ae3-44eb-817c-d843ec74d2f7/resource/46d8dc9d-a2f7-406c-ad73-a2668282f678/download/electrical_grid_zambia_15.csv)

**Local Copies (geoJson):** <br/>
DRC: [https://raw.githubusercontent.com/OSU-Battelle-Center/DRC-Ebola-Conflict/master/Data/electrical_grid_democratic_republic_of_congo_15.geojson](https://raw.githubusercontent.com/OSU-Battelle-Center/DRC-Ebola-Conflict/master/Data/electrical_grid_democratic_republic_of_congo_15.geojson)<br/>
Uganda: [https://raw.githubusercontent.com/OSU-Battelle-Center/DRC-Ebola-Conflict/master/Data/electrical_grid_uganda_15.geojson](https://raw.githubusercontent.com/OSU-Battelle-Center/DRC-Ebola-Conflict/master/Data/electrical_grid_uganda_15.geojson)<br/>
Zambia: [https://raw.githubusercontent.com/OSU-Battelle-Center/DRC-Ebola-Conflict/master/Data/electrical_grid_zambia_15.geojson](https://raw.githubusercontent.com/OSU-Battelle-Center/DRC-Ebola-Conflict/master/Data/electrical_grid_zambia_15.geojson)






