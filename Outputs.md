This will go over the different outputs of each step of the pipeline. This is everything that is output to the OUTPUT directory.

# Flat

* flat_off - The combined flat image from all the data labelled OFF
* flat_on - The combined flat image from all the data labelled ON
* flat_normed - The combined flat ON image divided by a normalization factor
* flat_on JSON - A JSON file storing the normalized background FWHM
* QA plots - Plots of the boundaries of the different orders determined from the flat images

# Register-Sky

* combined_sky - Combined sky image used for the calibration

# Wvlsol-Sky

Nothing is put into the output directory during this step. Everything that is done in this step is put into calibration directories

# Stellar/Extended-AB/ONOFF

* sn - The signal-to-noise
* spec - The extracted spectra
* spec2d - The 2D image after correcting for the shift but before averaging over y to get the spectra
* var2d - The 2D variance image
* variance - The variance spectra
* wvlcor_image - The wavelength corrected/shifted maps (data, variance, profile_map, mask)

# A0V-AB/ONOFF

* spec_flattened - The telluric correction and star model for the A0V observation