### [Back To Home](https://github.com/CityOfPhiladelphia/layerboard/wiki)

## main.js configures what your layerboard app contains

This is the main file of your app.  You are going to call "layerboard" and pass it a lot of information about what you want you app to contain.

At the top of the file, before you call "layerboard", you can put any other javascript you need to make things work - import statements, functions, variables...

If you have split much of the information for the config out into other files, you will have to start this file by importing those other files.

## Importing FontAwesome icons

You can use any icons from [FontAwesome](https://fontawesome.com/icons?d=gallery).  To do so, start this section of main.js with the following line:

    import { library } from '@fortawesome/fontawesome-svg-core';

Then you can import as many icons from Font Awesome that you want.  The packages "free-regular-svg-icons" and "free-solid-svg-icons" are automatically available to you as dependencies of other packages you have imported.  (You can add the pro packages to your project if you want.)

    import { faDotCircle } from '@fortawesome/free-regular-svg-icons/faDotCircle';
    import { faHome } from '@fortawesome/free-solid-svg-icons/faHome';
    import { faBook } from '@fortawesome/free-solid-svg-icons/faBook';

Finally, you have to add the imported icons to the library as follows:

    library.add(faDotCircle, faHome, faBook);

## Importing your other files

In a bundled Vue project, you can split all of the code that layerboard needs into as many files as you want.  Here is where you would import all of the files that you split your project into.  For example:

    import pave from './topics/pave';
    import snow from './topics/snow';

## Calling layerboard

Call layerboard as follows:

layerboard({

  });

In the gap, you have to add parameters for each of the required options below (and you *can* add them for the non-required options too).

## Configuration

main.js contains all of the final configuration specific to the app that you are creating.
