# AstroHelper
Welcome to the official Wiki of the AstroHelper project! Here you will find the documentation for all of the functions and further information on the project

1. [Idea](#Idea)
2. [Documentation](#Documentation)
    - [Most important functions](#Most-important-functions)
    - [Other functions](#Other-functions)

## Idea
The idea of this project is to make it simpler for hobby astronomers and astrophotographers to filter a list of viable objects and to plot all of the relevant data of the best objects. For that we consider the altitude and azimuth of the object at a given time and location. We also consider the morphological type, the size of the object in the telescope and the brightness. The functions then plot the best objects which are visible the longest in the night and have the highest percentage of the telescope covered.

## Documentation
To understand how the code functions we have designed this section as an overview of the most useful and other functions. Before we start, if you want to use the provided .txt files (highly recommended) you will need to run the following code:

```python
messier_arr = load_variable_column_file("Messier.txt")
NGC_arr = load_variable_column_file("NGC.txt")
IC_arr = load_variable_column_file("IC.txt")

data_arr = np.vstack((messier_arr, NGC_arr, IC_arr))
```
With that you have loaded all the Messier, NGC and IC objects with all the necessary data.

### Most important functions

#### Final_Best()
```PlotBestObjects```: This function will conduct a filter process. It will run the function ```Final_Best``` which filters the data and sorts it from best to worst. After that it will plot the trajectories for the best objects on a sky map with start and end time being the nautical dusk an dawn respectively (```PathViewer```). It also plots the azimuth and altitude of the object over time and it's size in the FOV. In this plot the surface brightness and the ratio of the FOV is displayed as well (```AdvancedViewer```).

```Final_Best```: This function filters the list of objects with SIMBAD data for morphological type, it calculates the surface brightness, ratio, filters for minimal zenith distance, time over altitude and sorts from best to worst.

```PathViewer```: This function takes in the objects and calculates the trajectories over the night. It then plots the trajectories of the ```k``` best objects on a map of the sky. The paths of the top 5 (default value) are coloured the rest is in black and white. The gradient is from nautical dusk to dawn.

```AdvancedViewer```: This function takes in the objects and plots their azimuth and altitude during the night. It also plots their ratio of the FOV and the actual size. The surface brightness is written out as well as shown with the saturation of the object in the FOV.

### Other functions

