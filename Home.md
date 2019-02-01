Welcome to the tellmewherei.live wiki!

This should probably be broken up in the future to a new page, but here are some thoughts I had on what data would be useful.  

## Introduction

This site is meant to provide a clearing house of all data someone might find useful and should ideally target 3 levels of people:

- People looking to move to Delaware who are interested in the basics: where are the schools, where are the parks, and commute times.  Basically anything that drives where one would want to live.  
- People who have just moved in a house or apartment that are looking for: where are the libraries, recreation areas, and where to vote.  These are people who are looking to enhance their quality of life and potentially get involved.  
- People who have lived in Delaware for a year or longer that are looking to get even more involved in their communities, engaging in things such as coastal zone cleanup, volunteering as a docent in a museum, and civic engagement like targeting high crime areas or dangerous intersections (also known as Vision Zero).  These are people who may now be empty nesters with suddenly large amounts of spare time and want to give back.  

With this much data available presentation in a clear and concise way will be of primary importance, so if you're looking to help out, consider this a learning opportunity in not only front-end code but mapping technologies as well. 

## Data Sources

Here are all the known data sources at the city, county, and state levels: 

| Government | Server | Type |
|-----|-----|-----|
| City of Wilmington | https://citypermit.wilmingtonde.gov/arcgis/rest/services/ | ArcGIS |
| City of Newark | https://services.arcgis.com/nQgBxn6WXyRCKVUz/arcgis/rest/services/ | ArcGIS |
| City of Dover | https://gis.dover.de.us/arcgis/rest/services/ | ArcGIS |
| New Castle County | https://gis.nccde.org/agsserver/rest/services/ | ArcGIS |
| Kent County | http://co.kent.de.us/arcgis/rest/services/ | ArcGIS |
| Sussex County | https://maps.sussexcountyde.gov/gis/rest/services/ | ArcGIS |
| Statewide | https://firstmap.delaware.gov/arcgis/rest/services/ | ArcGIS |
| Statewide | https://data.delaware.gov/ | Socrata

The ArcGIS interface is meant more GIS administrators so unfortunately it isn't the most user-friendly experience on the planet, so you have to poke around a bit and guess if all else fails.   

## Interesting Datasets

These are just a smattering of interesting datasets I came across.  The names give a pretty good idea of what the data is and, depending on the thoughtfulness of the GIS admin, the layer itself might contain descriptions for fields if not evident by sight.  

Adding any these to a map _should_ be as easy as replacing an existing URL on the tellmewherei.live map and reloading.  Depending on what you're drawing on the map, your code will probably have to be cognizant of what geometry type the data is.  Fortunately (at least with ArcGIS), the layer itself contains a `Geometry Type` field that will be one of `esriGeometryPoint `, `esriGeometryPolyline `, or `esriGeometryPolygon `.  There may be more but this is 99.9% of what you'll run across.  

This is by no means the entire list of datasets, there are literally hundreds available in Delaware.  

| Description | Granularity | URL |
| ----------- | ----------- | --- |
| Baseball Fields | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_Baseball_Fields/MapServer/0 |
| Libraries | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_Libraries/MapServer/0 |
| Historic Markers | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_HistoricMarkers/MapServer/0 |
| Business Licenses | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_Business_Licenses/MapServer/0 |
| Child-care facilities | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_ChildCareCenters/MapServer/0 | 
| Schools (private and public) | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_Schools/MapServer |
| Outdoor Recreation Areas | state | https://firstmap.delaware.gov/arcgis/rest/services/Society/DE_OutdoorRecreation/MapServer/0 |
| Speed Limits | state | https://firstmap.delaware.gov/arcgis/rest/services/Transportation/DE_Speed_Limits/MapServer/0 | 
| Election Districts | state | https://firstmap.delaware.gov/arcgis/rest/services/Boundaries/DE_Election_Boundaries/MapServer/0 |
| Zip Code Boundaries | county | https://gis.nccde.org/agsserver/rest/services/BaseMaps/Political/MapServer/4 |
| State Representatives | county | https://gis.nccde.org/agsserver/rest/services/BaseMaps/Political/MapServer/2 |
| Airport Zones | county | https://gis.nccde.org/agsserver/rest/services/BaseMaps/LandUse/MapServer/8 |
| Property Sales | county | https://gis.nccde.org/agsserver/rest/services/BaseMaps/PropertySales/MapServer |
| Permits | county | https://gis.nccde.org/agsserver/rest/services/CustomMaps/Permits/MapServer |
| Animal Problems | city | https://services.arcgis.com/nQgBxn6WXyRCKVUz/ArcGIS/rest/services/AnimalProblemReports/FeatureServer/0 |
| Crime Data by type | city | https://services.arcgis.com/nQgBxn6WXyRCKVUz/ArcGIS/rest/services/CrimeMap/FeatureServer |
| Newark Polling Places | city | https://services.arcgis.com/nQgBxn6WXyRCKVUz/ArcGIS/rest/services/ElectionPollingPlaces/FeatureServer/0 | 
| Trees of Wilmington | city |h ttps://citypermit.wilmingtonde.gov/arcgis/rest/services/AGS_GIS_PORTAL/TREES/MapServer |
| Water Quality | city | https://citypermit.wilmingtonde.gov/arcgis/rest/services/AGS_GIS_PORTAL/WATER_QUALITY/MapServer |

Feel free to add to the above list with any interesting datasets you encounter.  

## People Involved

Feel free to add yourself and expertise here.  If you're looking to get involved, feel free to reach out to a person on the list that can likely help based on what you'd like to help with.  

| Name | Github Username | Location | Expertise |
| ---- | --------------- | -------- | --------- |
| Stephen Hess | [trescube](https://github.com/trescube) | Wilmington | I know practically nothing about UI work but am adept at mapping and middleware/backend (though definitely not an expert).  I work for [Esri](https://dc.esri.com/) (which makes ArcGIS) and can answer ArcGIS-related questions, but I know nothing about Socrata. | 