The RIMAS pipeline is based off of the IGRINS pipeline and therefore has similar requirements in order to run. The main difference is that the RIMAS pipeline uses Pypeit to do the telluric correction.

* numpy
* scipy
* astropy
* stsci.image
* matplotlib
* pandas
* jinja2 
* pypeit

The order of pipeline processing is

1. flat
1. register-sky
1. wvlsol-sky
1. stellar-ab, extended-ab, stellar-onoff, extended-onoff
1. a0v-ab-pypeit, a0v-onoff-pyepit

To run the pipeline, you need to have a log file listing observation groups and recipe names to be applied. An example log file is in recipe_logs/ directory. 

For example, you would analyze an observation from 20231011 with the following process

    python ./igr_pipe.py flat 20231011 -band HK
    python ./igr_pipe.py register-sky 20231011 -band HK
    python ./igr_pipe.py wvlsol-sky 20231011 -bank HK
    python ./igr_pipe.py stellar-ab 20231011 -band HK
    python ./igr_pipe.py a0v-ab-pypeit 20231011 -band HK
    
This would analyze band "HK". The two possible options for this are "HK" and "YJ". It will read in a recipe file named "20231011.recipes" from the recipe_logs/ directory.

In order to run the a0v-ab-pypeit step, the telgrid file must be downloaded and stored in the appropriate directory for Pypeit.