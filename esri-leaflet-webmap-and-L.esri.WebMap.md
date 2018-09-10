### [Back To Home](https://github.com/CityOfPhiladelphia/layerboard/wiki)

# esri-leaflet-webmap and L.esri.WebMap

The esri-leaflet-webmap folder contains an adaptation of the project [L.esri.WebMap](https://github.com/ynunokawa/L.esri.WebMap), which we [forked](https://github.com/CityOfPhiladelphia/L.esri.WebMap).

Unfortunately, this cannot be included through its [npm link](https://www.npmjs.com/package/esri-leaflet-webmap) or [unpkg](https://unpkg.com/esri-leaflet-webmap@0.4.0/), because of a few changes that were made to it.

If changes are to be made in the future, clone the City of Philadelphia fork, make changes to the files in src, and run "npm run build".  Then copy the new compiled files from the dist folder to the esri-leaflet-webmap folder of openmaps.
