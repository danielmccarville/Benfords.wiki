This wiki page documents the verison history of Benfords.

## 1.00
This was the first version of Benfords. It included the core functions that still exist today, such as the fsd() and nsd() functions for getting significant digits, benfords() for comparisons to Benfords law and returning outputs. 

## 1.01
I made an error when packaging 1.00 for distribution. PyPi doesn't allow changes to published versions, so I corrected the error and published it as 1.01.

## 1.02
This update added several new features:
* benfords() now allows for second-order tests using the second_order parameter.
* Options to save plots as jpgs, as well as control the filenames of csv and jpg output.
* test() function introduced. Initially provides support for Cho and Gaines' d statistic.