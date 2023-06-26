In order to analyze an observation an recipe for analyzing the observation must be created. An example of a recipe log is shown below

    #RIMAS
    OBJNAME, OBJTYPE, GROUP1, GROUP2, EXPTIME, RECIPE, OBSIDS, FRAMETYPES
    # Available recipes : FLAT, THAR, SKY, A0V_AB, STELLAR_AB, EXTENDED_AB
    , FLAT, 1, 1, 30.000000, FLAT, 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61, OFF OFF OFF OFF OFF OFF OFF OFF OFF OFF ON ON ON ON ON ON ON ON ON ON
    ThAr, ARC, 1, 1, 10.000000, THAR, 62 63 64 65 66,
    RCor Bor, TAR, 1, 1, 60.000000, STELLAR_AB, 74 75 76 77, A B B A
    26 Ser, STD, 1, 1, 90.000000, A0V_AB, 78 79 80 81, A B B A
    ...

The only difference from the IGRINS recipes is that a "#RIMAS" must be put as the first line of the recipe file so that the code knows to use the RIMAS spectrograph. When you run the pipeline with a specific option (i.e. flat, register-sky, etc.) the corresponding option in the recipe file is loaded and tells the pipeline which observations to use for the analysis.

* The OBSIDS list the observations numbers used for the recipe. This will determine what files to read in
* The FRAMETYPES describe how the observations were taken (ON/OFF, A/B). For FLAT, (STELLAR/EXTENDED)_(AB/ONOFF) this describes how the different observations should be combined and how the spectra should be extracted from the combined image.