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

#### ````TelescopeData()````
````Python
    """
    This function takes your telescope data and saves it as a global variable. To omit using this function you can just declare the following variables:
    ```
    fl = 750
    Ps = 4.30
    x_ax = 5184
    y_ax = 3456
    ```
    with the variables corresponding to those needed for the function. The values provided here are the standard values
    
    Parameters
    ----------
    FocalLength : float, optional
        Focal Length of the telescope, by default 750
    PixelSize : int, optional
        pixel size of your sensor in μm, by default 4.30
    x_Pixels : int, optional
        number of pixels in your camera on the length, by default 5184
    y_Pixels : int, optional
        number of pixels in your camera on the width, by default 3456
    """
````
This function sets the given Telescope-Parameters as global variables for further use.

#### ```Final_Best()```

```Python
    """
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
```
 This function filters the list of objects with SIMBAD data for morphological type, it calculates the surface brightness, ratio, filters for minimal zenith distance, time over altitude and sorts from best to `

#### ```AdvancedViewer()```
```Python
    """
    Parameters
    ----------
    data : np.ndarray
        objects being plotted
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
    k : int
        no. of objects being plotted, by default 10
    Altitude_Reference : float,
        Reference at an definable altitude, by default 30
    """
```
This function takes in the objects and plots their azimuth and altitude during the night. It also plots their ratio of the FOV and the actual size. The surface brightness is written out as well as shown with the saturation of the object in the FOV.

#### ```PathViewer()```
````Python
    """
    Parameters
    ----------
    data : np.ndarray
        array of objects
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
    k : int
        number of objects to be plotted, by default 10
    colored : int
        top `n` objects to be coloured, must be <= `k`, by default 5
    """
````
This function takes in the objects and calculates the trajectories over the night. It then plots the trajectories of the ```k``` best objects on a map of the sky. The paths of the top 5 (default value) are coloured the rest is in black and white. The gradient is from nautical dusk to dawn.

#### ````PlotBestObjects()````
````Python
    """
    Parameters
    ----------
    objects : np.ndarray
        array of objects
    obs_date : str
        date of your observation in format `"YYYY-MM-DD"`
    timezone : str 
        your timezotestfunctions ne in format `"Europe/Berlin"`
    Lon : float, optional
        Longitude of observation point, by default 10.88846 (Dr. Remeis Observatory)
    Lat : float, optional
        Latitude of observation point, by default 49.88474 (Dr. Remeis Observatory)
    ele : float, optional
        elevation of observation point, by default 282 (Dr. Remeis Observatory)
    min_frac : float, optional
        minimum fraction of the object above the horizon, by default 0.08
    max_frac : float, optional
        maximum fraction of the object above the horizon, by default 1, if set to 0 there will be no maximum size for Objects
    Altitude_Threshold : float, optional
        Minimum altitude the object must rise above, by default 30
    Time_Threshold : float, optional
        Minimum time the object must be above `Altitude_Threshold`, by default 120
    Only_Galaxies : bool, optional
        If True, only galaxies are considered, by default 0
    k : int, optional
        number of objects to be plotted, by default 10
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
    colored : int, optional
        top `n` objects to be coloured, must be <= `k`, by default 5
    Altitude_Reference : float, optional
        Reference at an definable altitude, by default 30
    Remove_NaN : bool, optional
        If True, NaN values for size information are removed, by default 1
    """
````
This function will conduct a filter process. It will run the function ```Final_Best``` which filters the data and sorts it from best to worst. After that it will plot the trajectories for the best objects on a sky map with start and end time being the nautical dusk an dawn respectively (```PathViewer```). It also plots the azimuth and altitude of the object over time and it's size in the FOV. In this plot the surface brightness and the ratio of the FOV is displayed as well (```AdvancedViewer```).

#### ````TimeViewer()````
```Python
    """
    Parameters
    ----------
    objects_name: str, Name of the object to be observed in form of `"M101"`. Watch out for spelling and capital letters, else it may fail.
    timezone: str, optional
        your timezone in format `"Europe/Berlin"`, by default "Europe/Berlin"  
    """
```
This function plots the maximal altitude and the time of it with respect to the day of the year. The flat lines of the maximal time are data points beyond the 18:00 and 06:00 border.


### Other functions

