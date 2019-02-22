## RoadMap

In early 2019 the government of New Brunswick decided to no longer publish the flood forecast data in XML format.  Instead the data will be published in two HTML tables - one for the upper basin and one for the lower basin.  To support this change a python script is being developed to scrape the flood forecast data from the HTML tables and create an XML file.

**Future enhancements for RiverWatch_Web include:**
* Replace Google Maps API with ArcGIS JavaScript API to support additional map data and functionality
* Pan and zoom map automatically to a single flood forecast location when moving from a bar chart to the map
    * Perhaps add a "View on Map" link to each bar chart
* Add [Water Survey of Canada](https://www.canada.ca/en/environment-climate-change/services/water-overview/quantity/monitoring/survey.html) real-time stream gauge locations to the map (approximately 55 locations).
* Provide access to real-time [stream gauge data](https://wateroffice.ec.gc.ca/search/real_time_e.html)
* Add [Flood Risk Areas and Historical Floods](http://www.snb.ca/geonb1/e/DC/catalogue-E.asp) to the map using existing flood risk data from GeoNB Data Catalogue.  This will give an indication of areas that may be impacted by flooding
* Modify XML schema for alert.xml to support two new values: 1) IMPLEMENTED date forecast issued, and 2)date of next forecast
* IMPLEMENTED Modify alert.xml to include current water levels (but no forecast) for 4 new sites in the middle basin.  GNB is already publishing current water levels for these locations [here](http://www2.gnb.ca/content/gnb/en/news/public_alerts/river_watch/st_john_river_two-dayforecast.html):
    * Perth Andover
    * Simonds
    * Hartland
    * Woodstock
* IMPLEMENTED Update alertlevels.xml to include 4 new sites in the middle basin.  Must discuss with EMO to identify correct elevations for watch, warning, and flood levels for:
    * Perth Andover
    * Simonds
    * Hartland
    * Woodstock
* Create a database of past water level data for the 19 forecast locations (This may already exist in the Water Survey of Canada Hydat database)
* Provide access to past water level data - perhaps a check box on each graph labelled "last year's water level"
* Allow users to submit GPS tagged photos of flood waters and flood damage

**Completed enhancements for RiverWatch_Web include:**