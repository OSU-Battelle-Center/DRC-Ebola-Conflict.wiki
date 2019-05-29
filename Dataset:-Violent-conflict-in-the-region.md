# Violent conflict in the region
![](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Images/kivu_security.png)
**Host:** [Kivu Security Tracker](https://kivusecurity.org/map#)

**Data Link (JSON):** [https://kivusecurity.nyc3.cdn.digitaloceanspaces.com/production-incidents-api.json](https://kivusecurity.nyc3.cdn.digitaloceanspaces.com/production-incidents-api.json)

**Local Copy (geoJson):** [https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Data/kivu_security.geojson](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Data/kivu_security.geojson)

**Description:** Various incidents of violence as reported by the Congo Research Group at the NYU Center on International Cooperation and Human Rights Watch. See the [about page](https://kivusecurity.org/about/project) of the Kivu Security Tracker for more information

**Notes:** Data from source comes in a not-quite perfect geoJson format, meaning it can't be directly loading into the map with the ability to view the variables, because there are a lot of nested variables which the mapbox layer features can't read ([they are working on that](https://github.com/mapbox/mapbox-gl-js/issues/2434)). To correct for this, the no-so-geoJson was converted to a csv using this [JSON-to-CSV converter](http://convertcsv.com/json-to-csv.htm). Then in Excel we modified the column headers to include the standard Long/Lat info, and removed a number of unused columns to reach a much more manageable state. The [kivu_security.csv](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Data/kivu_security.csv) file is the output of these changes, which is then converted using the [csv2geojson](https://github.com/mapbox/csv2geojson) converter to produce the [kivu_security.geojson](https://github.com/OSU-Battelle-Center/DRC-Ebola-Conflict/blob/master/Data/kivu_security.geojson) file that is ultimately loaded as a layer in the map.