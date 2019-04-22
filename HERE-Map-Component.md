## Description
Displays a map using the HERE maps API

[Documentation](https://developer.here.com/documentation/maps/topics/overview.html)

## Features
* Display a map initially centred on one location 
* Add UI elements to the map
* Basic Control elements
   * Zoom
   * Pan
* Layer Manipulation

## Dependencies
**Main**

Needed for the core map to render

* Core Map 
   * <script src="http://js.api.here.com/v3/3.0/mapsjs-core.js" type="text/javascript" charset="utf-8"></script>
* Service Functions for the map
   * <script src="http://js.api.here.com/v3/3.0/mapsjs-service.js" type="text/javascript" charset="utf-8"></script>

**Optional**

* UI Elements for the map ie Zoom control buttons, scalebar etc
   * <script src="http://js.api.here.com/v3/3.0/mapsjs-ui.js" type="text/javascript" charset="utf-8"></script>
   * <link rel="stylesheet" type="text/css" href="http://js.api.here.com/v3/3.0/mapsjs-ui.css" />
* Map Events for the map ie onClick events + Pan 
  * <script src="http://js.api.here.com/v3/3.0/mapsjs-mapevents.js" type="text/javascript" charset="utf-8"></script>
