# Welcome to the layerboard wiki!

## What is layerboard ([@philly/layerboard](https://www.npmjs.com/package/@philly/layerboard) in [npmjs.com](https://npmjs.com))?

layerboard is a framework for creating apps for investigating data hosted in ArcGIS Online WebMaps. It shows a map panel on the right, and a list of layers on the left, which can be turned on and off on the map with checkboxes.

## The layerboard Source Code

The source code is all ES6 JavaScript, and uses the [Vue](https://vuejs.org/) framework.

This project is very similar to the project [mapboard](https://github.com/CityOfPhiladelphia/mapboard/wiki).  Many gaps in this wiki may be filled by information from the [mapboard wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki), especially the section on setting up a Vue Project.

A number of other github projects were forked and used in development - see more infomation about them [here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ForkedDependencies).

## Tutorial for Getting Set Up

The following tutorial from the Mapboard wiki will walk you through the basic steps of adding a layerboard component to an existing application:

### [mapboard wiki - Vue Project Tutorial](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)

## Reference Guide for Building an App

The following pages include details and links to further details in other libraries about how to include components in your layerboard instance:

### [Base Configuration](https://github.com/CityOfPhiladelphia/layerboard/wiki/Base-Configuration)

### [main.js](https://github.com/CityOfPhiladelphia/layerboard/wiki/main.js)

### [Topic Panel](https://github.com/CityOfPhiladelphia/layerboard/wiki/Layerboard-Topic-Panel)

### [Map Panel](https://github.com/CityOfPhiladelphia/layerboard/wiki/Layerboard-Map-Panel)

## Behind the Scenes

layerboard uses components and functions from other libraries created by the City of Philadelphia, including:

|Library|GitHub|GitHub wiki|npmjs.com|
|---|---|---|---|
|pvm|[phila-vue-mapping](https://github.com/CityOfPhiladelphia/phila-vue-mapping)|[wiki](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)|[@philly/vue-mapping](https://www.npmjs.com/package/@philly/vue-mapping)|
|pvc|[phila-vue-comps](https://github.com/CityOfPhiladelphia/phila-vue-comps)|[wiki](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki)|[@philly/vue-comps](https://www.npmjs.com/package/@philly/vue-comps)|
|pvd|[phila-vue-datafetch](https://github.com/CityOfPhiladelphia/phila-vue-datafetch)|[wiki](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)|[@philly/vue-datafetch](https://www.npmjs.com/package/@philly/vue-datafetch)|

See notes about [development here](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Development)
