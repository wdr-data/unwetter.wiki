## Map Generator

In order to provide editors additional information about current events, we generate a map of the state and mark the event area in the corresponding color.

In the config file, you can choose a list of states which will be plotted in case of generating a map.

The color scheme is strongly oriented on the DWD design and WDR corporate design.

To generate the map, we use [geojson-data](https://maps.dwd.de/geoserver/dwd/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=dwd%3AWarngebiete_Kreise&maxFeatures=50&outputFormat=application%2Fjson) provided by DWD [GeoServer](https://maps.dwd.de/geoserver/web/wicket/bookmarkable/org.geoserver.web.demo.MapPreviewPage?1). Onto the state map we plot the current affected event area given by the `event['geometry']`. 


