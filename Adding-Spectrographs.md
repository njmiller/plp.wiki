When modifying plp to allow it to analyze RIMAS data, we also made sure that it would be able to easily be modified to analyze other spectrographs. Here, we will describe what in the code needs to be modified to allow other spectrographs to be analyzed. This is just what is needed to hopefully get the code to run on the data from the spectrograph, named "Abc" for the purposed of this wiki page. We will give the filenames and what is needed to add to these files.

## procedures/detectors.py

In this file, you need to define the x- and y-dimensions of the detector in a ABCDetector class. You can also define a padding to add to the images in order to detect the edges of the orders. This is needed for Deveny as the edge of the single order is the edge of the detector. If we didn't add the padding, the way the code is written would not be able to detector the bottom boundary of the order.

## igrins_libs/resource_manager.py

In this file, you need to define an AbcBasenameHelper class which is used to convert obsdate, obsid, and detector name to/from filenames. In addition, you need to add an option to load the correct basename helper class in "get_igrins_resource_manager" function at the bottom of the file.