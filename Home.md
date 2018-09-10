# Welcome to the layerboard wiki!

## What is layerboard?

layerboard is a framework for creating apps for investigating data hosted by the City of Philadelphia. It shows a map panel on the right, and a list of layers on the left, which can be turned on and off on the map with checkboxes.

## The layerboard Source Code

The source code is all ES6 JavaScript, and uses the [Vue](https://vuejs.org/) framework, and is bundled using [Webpack](https://webpack.js.org/).  A number of other github projects were used in development - some of these were borderline abandoned projects, which we had to hack on in order to be able to use.


## Wiki Topics
* [esri-leaflet-webmap and L.esri.WebMap](https://github.com/CityOfPhiladelphia/openmaps/wiki/esri-leaflet-webmap-and-L.esri.WebMap)
* [esri-leaflet-legend](https://github.com/CityOfPhiladelphia/openmaps/wiki/esri-leaflet-legend-compat-src-edit.js)
* [leaflet-measure](https://github.com/CityOfPhiladelphia/openmaps/wiki/leaflet-measure)

## Behind the Scenes

Layerboard uses components and functions from other libraries created by the City of Philadelphia, including:

* #### [phila-vue-mapping](https://github.com/CityOfPhiladelphia/phila-vue-mapping) - see the [wiki here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
* #### [phila-vue-comps](https://github.com/CityOfPhiladelphia/phila-vue-comps) - see the [wiki here](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)
* #### [phila-vue-datafetch](https://github.com/CityOfPhiladelphia/phila-vue-datafetch) - see the [wiki here](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)

See notes about [development here](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Development)
