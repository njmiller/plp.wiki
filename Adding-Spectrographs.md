When modifying plp to allow it to analyze RIMAS data, we also made sure that it would be able to easily be modified to analyze other spectrographs. Here, we will describe what in the code needs to be modified to allow other spectrographs to be analyzed. This is just what is needed to hopefully get the code to run on the data from the spectrograph, named "Abc" for the purposed of this wiki page. We will give the filenames and what is needed to add to these files. Pretty much all of the modifications, other than the code needed to read in the files, is in the flat step of the pipeline.

## procedures/detectors.py

In this file, you need to define the x- and y-dimensions of the detector in a ABCDetector class. You can also define a padding to add to the images in order to detect the edges of the orders. This is needed for Deveny as the edge of the single order is the edge of the detector. If we didn't add the padding, the way the code is written would not be able to detector the bottom boundary of the order.

## igrins_libs/resource_manager.py

In this file, you need to define an AbcBasenameHelper class which is used to convert obsdate, obsid, and detector name to/from filenames. In addition, you need to add an option to load the correct basename helper class in "get_igrins_resource_manager" function at the bottom of the file.

## pipeline/main_recipe.py

In "iter_obsset", the default bands must be set if they are different from the default values used for IGRINS.

## procedures/procedures_flat.py

This has several spots that need to be modified. In "make_initial_flat_on", you need to add some code to describe if any processing need to be applied to all the raw images in the flat before being combined. In "identify_order_boundaries", a value for "max_sep_order" needs to be set based on the width of the orders and a value for "bound" should be set if a bound for the edge of the orders should be set. In "trace_order_boundaries", a value for "strict_objects" should be set based on whether you want separate detected objects to be stitched together to determine a single boundary and a value of "cent_x" should be set if the central area of the order may not be in the middle of the detector.