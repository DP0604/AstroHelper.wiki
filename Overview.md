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

````Python

def Final_Best(objects: np.ndarray, obs_date: str, timezone, Lon: float = 10.88846, Lat: float = 49.88474, ele: float = 282, min_frac: float = 0.08, max_frac: float = 1, Altitude_Threshold: float = 30, Time_Threshold: float = 120, Galaxies: bool = 0, Nebulae: bool = 0,Supernovae_remnants: bool = 0, Clusters: bool = 0, Stars: bool = 0, All: bool = 0, Remove_NaN: bool = 1):
    """
    This function takes in an array of objects with SIMBAD data, filters for morphological type, calculates surface brightness, ratio, filters for minimal zenith distance, time over altitude and sorts from best to worst.

    Parameters
    ----------
    objects : np.ndarray
        array of objects with data
    obs_date : str
        date of your observation in format `"YYYY-MM-DD"`
    timezone : str
        your timezone in format `"Europe/Berlin"`
    Lon : float, optional
        Longitude of observation point, by default 10.88846 (Dr. Remeis Observatory)
    Lat : float, optional
        Latitude of observation point, by default 49.88474 (Dr. Remeis Observatory)
    ele : float, optional
        elevation of observation point, by default 282 (Dr. Remeis Observatory)
    min_frac : float, optional
        minimal fraction of FOV, by default 0.08
    max_frac : float, optional
        maximal fraction of FOV, by default 1, if set to 0 there will be no maximum size for Objects
    Altitude_Threshold : float, optional
        minimal altitude, by default 30
    Time_Threshold : float, optional
        minimal time over `Altitude_Threshold`, by default 120
    Galaxies : bool, optional
        Filter for galaxies, by default 0
    Nebulae : bool, optional
        Filter for nebulae, by default 0
    Supernovae_remnants : bool, optional
        Filter for supernova remnants, by default 0
    Clusters : bool, optional
        Filter for clusters, by default 0
    Stars : bool, optional
        Filter for stars, by default 0
    All : bool, optional
        Filter for all types, by default 0
    Remove_NaN : bool, optional
        removes NaN in ratio and surface brightness recommended do not touch, by default 1

    Returns
    -------
    np.ndarray
        filtered object array
    """  
    objects_filtered = Type_filter(objects, Galaxies = Galaxies, Nebulae = Nebulae, Supernovae_remnants = Supernovae_remnants, Clusters = Clusters, Stars = Stars, All = All)
    objects_filtered = Surface_Brightness(objects_filtered)
    objects_filtered = ratio(objects_filtered, min_frac, max_frac, Remove_NaN)
    objects_filtered = min_zenith_filter(objects_filtered,Lat, 40)
    objects_filtered = time_over_x_filter(objects_filtered, obs_date, timezone, Lon, Lat, ele, Altitude_Threshold, Time_Threshold)
    if objects_filtered is None:
        print("No night time")
        return None
    else:
        objects_filtered = time_over_x(objects_filtered, obs_date, timezone, Lon, Lat, ele, Altitude_Threshold)
        objects_filtered = np.array(sorted(objects_filtered, key=lambda x: ( float(x[-1]), float(x[4])), reverse = True),dtype = object)
        return objects_filtered
```

```PlotBestObjects```: This function will conduct a filter process. It will run the function ```Final_Best``` which filters the data and sorts it from best to worst. After that it will plot the trajectories for the best objects on a sky map with start and end time being the nautical dusk an dawn respectively (```PathViewer```). It also plots the azimuth and altitude of the object over time and it's size in the FOV. In this plot the surface brightness and the ratio of the FOV is displayed as well (```AdvancedViewer```).

```Final_Best```: This function filters the list of objects with SIMBAD data for morphological type, it calculates the surface brightness, ratio, filters for minimal zenith distance, time over altitude and sorts from best to worst.

```PathViewer```: This function takes in the objects and calculates the trajectories over the night. It then plots the trajectories of the ```k``` best objects on a map of the sky. The paths of the top 5 (default value) are coloured the rest is in black and white. The gradient is from nautical dusk to dawn.

```AdvancedViewer```: This function takes in the objects and plots their azimuth and altitude during the night. It also plots their ratio of the FOV and the actual size. The surface brightness is written out as well as shown with the saturation of the object in the FOV.

### Other functions

