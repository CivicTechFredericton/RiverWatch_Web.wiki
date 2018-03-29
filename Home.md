# Welcome to the RiverWatch_Web wiki!  
**Created by volunteers at [Civic Tech Fredericton](https://www.civictechfredericton.com/)**

## Description
RiverWatch_Web is a website for the distribution of flood forecast data for 19 communities in the Saint John River Basin in New Brunswick, Canada.  The flood forecast data is provided by the Government of New Brunswick (GNB) and distributed as open data in XML format.  Flood forecasts are issued during the spring freshet (mid-March until late May) and at other times when water levels are high.  Forecasts are typically issued near midday and the frequency varies from several days to daily.  Forecast frequency is primarily dictated by how quickly the water levels are rising.

RiverWatch_web was created to replace an older website that was built with Adobe Flex and required the Adobe Flash Player.  Therefore the older website is not compatible with mobile devices.  During flood events some people may only have access to a mobiles device if they have been flooded out of their home.  It is very important that the flood forecast data is available on mobile devices.  RiverWatch_Web has a mobile first / responsive design that works well on all screen sizes

**The production version of the RiverWatch_Web website is hosted by Service New Brunswick at [geonb.snb.ca/rwm](http://geonb.snb.ca/rwm)**

## RoadMap
Future enhancements for RiverWatch_Web include:
* Replace Google Maps API with ArcGIS JavaScript API to support additional map data and functionality
* Pan and zoom map automatically to a single flood forecast location when moving from a bar chart to the map
    * Perhaps add a "View on Map" link to each bar chart
* Add [Water Survey of Canada](https://www.canada.ca/en/environment-climate-change/services/water-overview/quantity/monitoring/survey.html) real-time stream gauge locations to the map (approximately 55 locations).
* Provide access to real-time [stream gauge data](https://wateroffice.ec.gc.ca/search/real_time_e.html)
* Add [Flood Risk Areas and Historical Floods](http://www.snb.ca/geonb1/e/DC/catalogue-E.asp) to the map using existing flood risk data from GeoNB Data Catalogue.  This will give an indication of areas that may be impacted by flooding
* Modify XML schema for alert.xml to support two new values: 1)date forecast issued, and 2)date of next forecast
    * GNB will require support to modify or rewrite the program used to generate XML files
    * GNB produces 2 CSV files which are used as input to generate the alert.xml file:
        * 1 CSV file for the Upper basin
        * 1 CSV file for the Lower basin
* Modify alert.xml to include current water levels (but no forecast) for 4 new sites in the middle basin.  GNB is already publishing current water levels for these locations [here](http://www2.gnb.ca/content/gnb/en/news/public_alerts/river_watch/st_john_river_two-dayforecast.html):
    * Perth Andover
    * Simonds
    * Hartland
    * Woodstock
* Update alertlevels.xml to include 4 new sites in the middle basin.  Must discuss with EMO to identify correct elevations for watch, warning, and flood levels for:
    * Perth Andover
    * Simonds
    * Hartland
    * Woodstock
* Allow users to submit GPS tagged photos of flood waters and flood damage