This will go over the different outputs of each step of the pipeline. This is everything that is output to the OUTPUT directory.

# Flat

* flat_off - The combined flat OFF image
* flat_on - The combined flat ON image
* flat_normed - The combined flat ON image divided by a normalization factor
* flat_on JSON - A JSON file storing the normalized background FWHM
* QA plots - Plots of the boundaries of the different orders determined from the flat images

# Register-Sky

* combined_sky - Combined sky image used for the calibration

# Wvlsol-Sky

Nothing is put into the output directory during this step. Everything that is done in this step is put into calibration directories

# Stellar/Extended-AB/ONOFF

* sn
* spec
* spec2d
* var2d
* variance
* wvlcor_image
# A0V-AB/ONOFF