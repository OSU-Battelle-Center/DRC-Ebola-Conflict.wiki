## Data Management Process (Work In-Progress)

This site utilizes data from a number of sources. In order to effectively manage the data, and maintain a clean website, we have created the following workflow for new datasets that is outlined below.

### 1. Data Ingestion/Review
When a dataset is identified as potentially useful to the DRC Ebola Conflict map, a data card is created in the team's Trello to track its progress from ingestion to visualization. It is at this point that initial research should be conducted on the data including how it was collected, who collected it, how detailed it is, and how it might be useful for further analysis. If the dataset is deemed useful enough to be considered, then a Dataset Wiki page [example here](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/wiki/Dataset:-Kivu-Security) should be created to document these variables.
### 2. Data Conversion
The ideal dataset for us to plot on the map is the geoJson format. Many datasets usually come in as XLSX, CSV, JSON, or other forms, so we have developed a standard pipeline to get datasets into this format. 
![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/data_conversion.png)<br/>
**a.**   Many JSON formats do not conform to the geoJson standard format. We have found that a relatively simple way to convert from JSON to geoJson is to convert it first into a CSV using the [json-to-csv](http://convertcsv.com/json-to-csv.htm) file converter, followed by the conversion into a geoJson using the [csv2geojson](https://github.com/mapbox/csv2geojson) file converter.<br/>
**b.**   Data imported as an XLSX can be simply saved as a CSV file using Excel. Filters, macros, and other features of Excel files will need to be disabled when saving to this format. Once saved as a CSV, the same [csv2geojson](https://github.com/mapbox/csv2geojson) tool from above can be used to generate a geoJson file.<br/>
**c.**   Converting CSV files to geoJson files is the most straightforward approach, and we will use the same [csv2geojson](https://github.com/mapbox/csv2geojson) tool from before.<br/>
**d.**   Use the [myGeoData](https://mygeodata.cloud/converter/) tool for converting KMLs, SHPs, and other map files not listed above. If this doesn't work, then get creative.

### 3. Data Analysis/Cleanup
After the conversion steps the data may have lost some key values. This is a good point to review through the data, and datermine whether any additional steps need to be taken to improve the quality of the data.

### 4. Data Visualization
Once the data is ready to be mapped, update the Dataset Wiki page from Step 1 with the final location of the dataset within GitHub, detailed information about the data, notes on the conversion steps, and links to the original source. From here, the `index.html` file will be modified to include importing this layer to the master map by referencing the URL of the geoJson either stored in GitHub, or from the original source.