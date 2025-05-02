# AstroHelper
Welcome to the official Wiki of the AstroHelper project! Here you will find the documentation for all of the functions and further information on the project

1. [Idea](#Idea)
2. [Documentation](#Documentation)
    - [Most important functions](#Most-important-functions)
        - [TelescopeData()](#TelescopeData)
        - [Final_Best()](#Final_Best)
        - [AdvancedViewer()](#AdvancedViewer)
        - [PathViewer()](#PathViewer)
        - [PlotBestObjects()](#PlotBestObjects)
        - [TimeViewer()](#TimeViewer)
    - [Other functions](#Other-functions)
        - [dms_to_deg()](#dms_to_deg)
        - [deg_to_dms()](#deg_to_dms)
        - [hms_to_deg()](#hms_to_deg)
        - [H_to_hms()](#H_to_hms)
        - [deg_to_rad()](#deg_to_rad)
        - [rad_to_deg()](#rad_to_deg)
        - [Surface_Brightness()](#Surface_Brightness)
        - [Az_Alt()](#Az_Alt)
        - [zenith_distance()](#zenith_distance)
        - [extract_messier_name()](#extract_messier_name)
        - [extract_NGC_name()](#extract_NGC_name)
        - [extract_IC_name()](#extract_IC_name)
        - [Simbad_extraction_with_ned()](#Simbad_extraction_with_ned)
        - [load_variable_column_file()](#load_variable_column_file)
        - [Type_filter()](#Type_filter)
        - [Fov()](#Fov)
        - [Ratio()](#Ratio)
        - [ratio()](#ratio)
        - [min_zenith_distance()](#min_zenith_distance)
        - [min_zenith_filter()](#min_zenith_filter)
        - [time_over_x_filter()](#time_over_x_filter)
        - [time_over_x()](#time_over_x)
        - [mapping()](#mapping)
        - [generate_grid()](#generate_grid)
        - [add_column_of_ones()](#add_column_of_ones)
        - [color_map()](#color_map)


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
    This function plots the maximal altitude and the time of it with respect to the day of the year. The flat lines of the maximal time are data points beyond the 18:00 and 06:00 border.

    Parameters
    ----------
    object_name : str
        Name of the object to be observed in form of `"M101"`. Watch out for spelling and capital letters, else it may fail.
    timezone : str, optional
        your timezone in format `"Europe/Berlin"`, by default "Europe/Berlin"
    AbsoluteTime : bool, optional
        if True gives amount of time abov 30° in minutes, if False gives it in percentage, by default 1
    Lon : float, optional
        Longitude of observation point, by default 10.88846 (Dr. Remeis Observatory)
    Lat : float, optional
        Latitude of observation point, by default 49.88474 (Dr. Remeis Observatory)
    ele : float, optional
        elevation of observation point, by default 282 (Dr. Remeis Observatory)
    Altitude_Threshold : float, optional
        Minimum altitude the object must rise above, by default 30
    """
```
This function plots the maximal altitude and the time of it with respect to the day of the year. The flat lines of the maximal time are data points beyond the 18:00 and 06:00 border.


### Other functions



#### ```dms_to_deg()```
    
```python
    """ This function takes coordinates in the format of degree:minute:second and calculates into decimal degrees.
    
    Parameters
    ----------
    d : float
        Degrees
    m : float
        Minutes
    s : float
        Seconds
    
    Returns
    -------
    float
        d:m:s in decimal degrees"""
```

#### ```deg_to_dms()```
    
```python
    """ This function takes coordinates in the format of decimal degrees and calculates into degree:minute:second.
    
    Parameters
    ----------
    degrees : float
        Angle in degrees
    
    Returns
    -------
    tuple[int, int, float]
        Degrees, minutes, seconds
    """
```

#### ```hms_to_deg()```
```python
    """ This function takes coordinates in the format of hours:minute:second and calculates into decimal degrees.
    Parameters
    ----------
    h : float
        Hours
    m : float
        Minutes
    s : float
        Seconds

    Returns
    -------
    float
        h:m:s in decimal degrees
    """
```

#### ```H_to_hms()```
```python
    """ This function takes coordinates in the format of decimal hours and calculates into hours:minutes:seconds.
    
    Parameters
    ----------
    H : float
        Hours
        
    Returns
    -------
    tuple[int, int, float]
        Hours, minutes, seconds
    """
```

#### ```deg_to_rad()```
```python
    """This function takes degrees and calculates into radians.
    
    Parameters
    ----------
    degrees : float
        Angle in degrees
    
    Returns
    -------
    float
        Angle in radians
    """
```

#### ```rad_to_deg()```
```python
    """This function takes radians and calculates into degrees.
    
    Parameters
    ----------
    rad : float
        Angle in radians

    Returns
    -------
    float
        Converted angle
    """
```

#### ```Surface_Brightness()```

```python
    """
    This function calculates the surface brightness of the object

    Parameters
    ----------
    objects : np.ndarray
        array of objects with data

    Returns
    -------
    np.ndarray
        array with surface brightness data
    """
```

#### ```Az_Alt()```

```python
    """
    This function converts equatorial coordinates (RA,DEC) into horizontal coordinates (Alt,Az) for a given time.

    Parameters
    ----------
    zeit_jd : float
        Time in Julian date
    ra_deg : float
        Right ascension in degrees
    dec_deg : float
        Declination in degrees
    Lon : float, optional
        Longitude of your observation point, by default 10.88846 (Dr. Remeis Observatory)
    Lat : float, optional
        Latitude of your observation point, by default 49.88474 (Dr. Remeis Observatory)

    Returns
    -------
    tuple[float, float]
        Azimuth of given position in degrees, Altitude of given position in degrees
    """
```

#### ```zenith_distance()```
```python
    """
    Calculates the distance from the Zenith for a given Altitude.

    Parameters
    ----------
    Altitude : float
        Altitude in degrees

    Returns
    -------
    float
        Distance from zenith
    """
```

#### ```extract_messier_name()```

```python
    """
    Check if an object's ID list contains a Messier name.

    Calls an object -> splits the name using the delimiter '|' used by SIMBAD
    -> strips the white spaces -> checks if there is an "Messier" or "M" -> filters the object out of the list

    Parameters
    ----------
    object_ids : list
        List of object IDs
    """
```

#### ```extract_NGC_name()```

```python
    """
    Check if an object's ID list contains a NGC name.

    Calls an object -> splits the name using the delimiter '|' used by SIMBAD
    -> strips the white spaces -> checks if there is an "NGC" -> filters the object out of the list

    Parameters
    ----------
    object_ids : list
        List of object IDs
    """
```

#### ```extract_IC_name()```

```python
    """
    Check if an object's ID list contains a IC name.

    Calls an object -> splits the name using the delimiter '|' used by SIMBAD
    -> strips the white spaces -> checks if there is an "IC" -> filters the object out of the list

    Parameters
    ----------
    object_ids : list
        List of object IDs
    """
```

#### ```Simbad_extraction_with_ned()```
    
```python
    """
    This function conducts a query of SIMBAD and NED. It pulls the data for RA, DEC, dimensions, flux, morphological type, 
    and NED type. Then it creates a list of all objects. The list of objects is saved as `[name].txt`.

    Parameters
    ----------
    objects : list
        A list of all objects
    name : str
        Name of list to be saved as `[name].txt`
    batch_size : int, optional
        Size over which loop iterates, by default 200

    Returns
    -------
    np.ndarray
        NumPy array consisting of data of the filtered objects
    """
```

#### ```load_variable_column_file()```

```python
    """
    This function loads a ```.txt``` file object lists. Because of the function :obj:`Simbad_extraction` some objects do not have values for their morphological type. This function pads those cells and adds a `NaN` so that the resulting table is consistent.

    Parameters
    ----------
    filename : str
        Name of the file in form of `[NAME_OF_FILE].txt`

    Returns
    -------
    np.ndarray
        Padded data from `.txt` file as NumPy array with elements as strings
    """
```

#### ```Type_filter()```

```python
    """
    Function filters the objects according to their type.

    Parameters
    ----------
    Objects : np.ndarray
        Array of objects with data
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

    Returns
    -------
    np.ndarray
        Array of filtered objects with data
    """
```

#### ```Fov()```

```python
    """
    This function calculates the Field-of-View of your telescope.

    Parameters
    ----------
    L : float
        Length of the telescope

    Returns
    -------
    float
        Field-of-View
    """
```

#### ```Ratio()```

```python
    """
    This function calculates the percentage the objects diagonal takes in relation to the diagonal of the FOV.

    Parameters
    ----------
    object_row : np.ndarray
        array of object data

    Returns
    -------
    float
        ratio of diagonal to FOV-diagonal in percent
    """
```

#### ```ratio()```

```python
    """
    This function filters the array with objects with respect to their ratio to the diagonal of the FOV.

    Parameters
    ----------
    object_arr : np.ndarray
        array of objects
    min_frac : float, optional
        minimum fraction object should take up in the FOV, by default 0.08
    max_frac : float, optional
        maximum fraction object should take up in the FOV, by default 1, if set to 0 there will bebe no maximum size for Objects
    Remove_NaN : bool, optional
        removing objects with either maj_ax or min_ax value NaN, by default 1

    Returns
    -------
    np.ndarray
        masked array of objects
    """
```

#### ```min_zenith_distance()```

```python
    """ Calculates the minimal zenith distance using the declination.

    Parameters
    ----------
    dec_deg : float
        Declination in degrees
    Lat : float
        Latitude of the observation point in degrees
    Returns
    -------
    float
        minimal zenith distance for each object
    """
```

#### ```min_zenith_filter()```

```python
    """ This function filters objects by their minimal zenith distance. Filters out all Objects which never reach an Alltitude of atleast 90 - `baseline`.

    Parameters
    ----------
    data_FOV : np.ndarray
        array of objects in the FOV
    Lat : float
        Latitude of the observation point in degrees
    baseline : float, optional
        minimal zenith distance, by default 40

    Returns
    -------
    np.ndarray
        Array with collumns removed, where objects never reach the minimum Alltitude.
    """
```

#### ```time_over_x_filter()```

```python
    """
    This function deletes all objects inside a list which are not visible for Time_Threshold minutes over the Altitude_Threshold.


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
    Altitude_Threshold : float, optional
        Minimum altitude the object must rise above, by default 30
    Time_Threshold : float, optional
        Minimum time the object must be above `Altitude_Threshold`, by default 120

    Returns
    -------
    np.ndarray
        array with deleted data not fulfilling the conditions
    """
```

#### ```time_over_x()```

```python
    """This function calculates the time an object is over Altitude_Threshold.

    Parameters
    ----------
    data : np.ndarray
        array of objects
    obs_date : str
        observation date in form of `"YYYY-MM-DD"`
    timezone : str
        your timezone in format `"Europe/Berlin"`
    Lon : float, optional
        Longitude of observation point, by default 10.88846 (Dr. Remeis Observatory)
    Lat : float, optional
        Longitude of observation point, by default 49.88474 (Dr. Remeis Observatory)
    ele : float, optional
        Longitude of observation point, by default 282 (Dr. Remeis Observatory)
    Altitude_Threshold : float, optional
        Minimum altitude the object must rise above, by default 30

    Returns
    -------
    np.ndarray
        appended array of objects with duration over `Altitude_Threshold` in minutes
    """
```

#### ```mapping()```

```python
    """
    This function plots objects on a Right ascension in hours (0 - 24) and declination (-90° - 90°).

    Parameters
    ----------
    objects : list
        List of objects to be plotted
    
    """
```

#### ```generate_grid()```

```python
    """
    Generates a 2D grid of n evenly spaced points.
    Column 1: X-coordinates (0 to 360)
    Column 2: Y-coordinates (-90 to 90)

    Parameters
    ----------
    n : int
        number of evenly spaced points

    Returns
    -------
    np.ndarray
        array of evenly spaced points
    """
```

#### ```add_column_of_ones()```

```python
    """
    Adds a column of ones to the front of a 2D NumPy array.

    Parameters
    ----------
    array : np.ndarray
        array of data

    Returns
    -------
    np.ndarray
        array of data with column of ones
    """
```

#### ```color_map()```

```python
    """Function that takes arrays with position (RA,DEC) and "time above 30° Alt"(t30) values. And plots them in a colormap. Also plots a contour line for a specifiable t30 t.

    Parameters
    ----------
    data : array
        2D-array with RA-values in 2nd collumn DEC-values in 3rd collumn and no. of minutes above 30° Alt in last collumn. (Rest is irrelevant for this function)
    t : float
        minutes-hurdle
    resolution : float
        number of gridpoints.
    """
```
