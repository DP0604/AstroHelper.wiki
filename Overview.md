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

```PlotBestObjects```: This function will conduct a filter process. It will run the function ```FinalBest``` which filters the data and sorts it from best to worst.

### Other functions