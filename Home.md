# SPICE IDL Quicklook and Data Analysis Software

If you find any bugs, please [report the issue](https://github.com/ITA-Solar/solo-spice-ql/issues) or send an e-mail to prits-group@astro.uio.no

## Table of Content

- [Setup](#setup)
- [Quicklook Software](#quicklook-software)
- [Data Analysis Software](#data-analysis-software)
- [General Utilities](#general-utilities)
- [SPICE Data Object](#spice-data-object)
- [File Management Utilities](#file-management-utilities)
- [Currently Planned Software](#currently-planned-software)
- [Level 3 Data Products](#level-3-data-products)
- [SPICE unspecific tools](#spice-unspecific-tools)
- [For Developers](#for-developers)

## Setup
In your shell startup configuration file or in IDL_STARTUP, include SPICE in the `SSW_INSTR` environment variable and define the `SPICE_DATA` environment variable:
```
setenv SSW_INSTR "gen so spice"
setenv SPICE_DATA "~/spice_data"
```
Update SolarSoft to include the SPICE tools:
```
ssw_upgrade, /so, /spice, /iris, /spawn
```


## Quicklook Software

All quicklook software can be accessed through the GUI [[SPICE_XFILES|spice_xfiles]]. You can call it using this command:
```
IDL> spice_xfiles
```
This will open a window, which lets you search your local hard disk for spice files. Selecting a level 2 file will call [[SPICE_XCONTROL|spice_xcontrol]], which in turn opens a new window. In this window you'll get an overview of the content of the selected FITS file, and you can access the different quicklook software, which are:

* [[SPICE_XDETECTOR|spice_xdetector]]: This tool displays the windows superimposed on the whole SPICE detector.
* [[SPICE_RASTER_BROWSER|spice_raster_browser]]: This routine is used to browse 3D SPICE data-cubes.
* [[SPICE_XRASTER|spice_xraster]]: This tool displays all exposures of the selected windows in a row.
* [[SPICE_XWHISKER|spice_xwhisker]]: This tool is used to display 2-D spectroscopic data as whisker plots (images), i.e. Intensity[wavelength, y]. FITS file must contain more than one exposure.
* [[SPICE_XMAP|spice_xmap]]: This tool is used to display 2-D (or higher) data. FITS file must contain more than one exposure.

Selecting a level 3 file will call [[SPICE_XCONTROL_L23|SPICE_XCONTROL_L23]], which in turn opens a new window. This gives you an overview of existing level 2 and level 3 data of the selected file.

## Data Analysis Software

* SPICE wrapper for xcfit (Interactive line fitting)
    * [[SPICE_DATA::xcfit_block|SPICE_DATA::xcfit_block]]
    * Initial working version
    ```
    ana = spice_data->xcfit_block(window_index)
    ```
Coming soon:
* “Masking” - averaging spectra over spatial regions (à la eis_mask_spectrum/pixel_mask_gui)


## General Utilities

* [[SPICE_GETWINDATA|SPICE_GETWINDATA]]: This routine returns the SPICE data structure for one spectral window. The format is chosen to copy the Hinode/EIS routine EIS_GETWINDATA.


## SPICE Data Object

We defined a SPICE data object, called [[SPICE_DATA|spice_data]], which can be initiated with a SPICE FITS file. This object contains many methods to handle the data and the header contained in the given FITS file. It can be created using this command:
```
IDL> obj = spice_data(spice_file)
IDL> obj->help
```
NOTE: It is a little-known but very handy feature of IDL objects that you can simply write ```class_name(<constructor params>)``` instead of ```obj_new('class_name',<constructor params>)```.

The second line will print out all available methods of the object.

## File Management Utilities

There are several useful tools to manage SPICE files:
* [[SPICE_WGET_FILES|spice_wget_files]]: This tool mirrors SPICE FITS files from Oslo and cleans up any old files no longer on the server.
* [[SPICE_INGEST|spice_ingest]]: This tool will move your downloaded SPICE FITS files to the appropriate location in your $SPICE_DATA path.
* [[SPICE_INGEST_REORDER|spice_ingest_reorder]]: This routine can be used to reorder your SPICE files.
* [[SPICE_FIND_FILE|spice_find_file]]: This program is also used by [[SPICE_XFILES|spice_xfiles]]. It is a very flexible tool to search for files on your local hard drive.
* [[SPICE_CAT|spice_cat]]: This program allows filtering/sorting/selection of the contents in spice_catalog.txt which contains information about all available (not necessarily locally) SPICE FITS files.
* [[SPICE_GEN_CAT|spice_gen_cat]]: This program creates a file called spice_catalog.txt in the $SPICE_DATA/ directory (but other paths can be specified), with various information on the content of the files found in the directory hierarchy below that path.
* [[SPICE_FILE2INFO|spice_file2info]]: This routine takes as input a SPICE filename (or list of files) and extracts information from the filename.
* [[SPICE_REMOVE_OLD_FILES|spice_remove_old_files]]: Remove earlier versions of SPICE fits files.


## Currently Planned Software

The plan is to provide approximately the same functionality for SPICE data as what is already available for IRIS/EIS data. Much of this is achieved by ensuring that SPICE data are stored and handled in IDL in a similar way to data from IRIS/EIS. Nevertheless, significant changes to the existing software may be necessary to account for differences in instrument data.  
Below is a top-level listing of functionalities, in a rough and preliminary prioritised order, with reference to corresponding heritage routines in parentheses (where appropriate). Note that not all software will necessarily be available for the first remote sensing window, hence prioritization is important.  
In general, all functionalities in the heritage routines will be preserved as far as technically possible.

* SPICE object (iris_data)
    * [[SPICE_DATA|spice_data]]
    * Implemented, continuous improvement
    ```
    obj = spice_data(spice_file)
    obj->help
    ```
* DEPRECATED: Routine to read SPICE FITS file into an object (iris_obj)
    * [[SPICE_OBJECT|spice_object]]
    * Done (but now deprecated, use simply ``spice_data(spice_file)```)
    ```
    obj = spice_object(spice_file)
    obj->help
    ```
* A 3D data-cube viewer (iris_raster_browser)
    * [[SPICE_RASTER_BROWSER|spice_raster_browser]]
    * Initial working version
    * Dumbbells are shown
    ```
    spice_raster_browser, spice_file/spice_object [, quiet=quiet, yoffsets=yoffsets, $
        chunk_size=chunk_size, retina=retina, no_goes=no_goes]
    ```
* Whisker plot viewer (iris_xwhisker)
    * [[SPICE_XWHISKER|spice_xwhisker]]
    * Initial working version
    * Animation with ximovie doesn’t work yet, might be a bigger change
    ```
    spice_xwhisker, spice_file/spice_object, line [, group_leader=group_leader, ncolors = ncolors]
    ```
* Detector data extraction (iris_getwindata)
    * [[SPICE_GETWINDATA|SPICE_GETWINDATA]]
    * Initial working version
    * Keywords _keep_sat_, _calib_ and _perang_ are ignored for now
    ```
    data = spice_getwindata, spice_file/spice_object, window_index [, keep_sat=keep_sat, $
        clean=clean, wrange=wrange, ixrange=ixrange, normalize=normalize, $
        calib=calib, perang=perang, verbose=verbose, quiet=quiet]
    ```
* Detector viewer (iris_xdetector)
    * [[SPICE_XDETECTOR|spice_xdetector]]
    * Initial working version
    * binned images including intensity (1D) images expanded correctly
    * Dumbbells shown correctly
    * Animation with ximovie doesn’t work yet, might be a bigger change
    ```
    spice_xdetector, spice_file/spice_object, window_indices [, group_leader=group_leader, $
        ncolors = ncolors]
    ```
* Spectroheliogram viewer (iris_xraster)
    * [[SPICE_XRASTER|spice_xraster]]
    * Initial working version
    * Animation with ximovie doesn’t work yet, might be a bigger change
    ```
    spice_xraster, spice_file/spice_object, window_indices [, group_leader=group_leader, $
        ncolors = ncolors]
    ```
* Intensity map viewer (iris_xmap)
    * [[SPICE_XMAP|spice_xmap]]
    * Initial working version
    ```
    spice_xmap, spice_file/spice_object [, linelist = window_index, group_leader=group_leader, $
        ncolors = ncolors]
    ```
* Interactive line fitting (xcfit)
    * [[SPICE_DATA::xcfit_block|spice_data_xcfit_block]]
    * Initial working version
    ```
    ana = spice_object->xcfit_block(window_index)
    ```
* “Masking” - averaging spectra over spatial regions (eis_mask_spectrum/pixel_mask_gui)
* S/W assisting in organization of SPICE files on user’s computer (iris_ingest, iris_find_file)
    * Implemented
    * [[SPICE_INGEST|spice_ingest]]
    * [[SPICE_FIND_FILE|spice_find_file]]
    ```
    spice_ingest, Filename [, force=force, index=index, help=help]
    Result = spice_find_file(Time [, LEVEL=LEVEL, TOP_DIR=TOP_DIR, COUNT=COUNT, /SEQUENCE, /ALL, /QUIET ] )
    ```
* GUI for selection of files and quicklook tools (iris_xfiles, iris_xcontrol)
    * [[SPICE_XFILES|spice_xfiles]]
    * [[SPICE_XCONTROL|spice_xcontrol]]
    * Implemented
    * spice_xcontrol will be called by spice_xfiles when user selects a file
    ```
    spice_xfiles
    ```
* Display EUI/PHI images similar to IRIS SJI images (iris_raster_browser)
* Display STIX data similar to GOES data (iris_raster_browser)


## Level 3 Data Products

Level 2 data for SPICE will be fully-calibrated data-sets, with instrumental effects removed. Level 3 data products will be physical quantities derived from integrated emission line intensities. For example, temperature, density and FIP bias maps. The first step in generating such maps will be automatic Gaussian fitting of the observed emission lines. This will be done with the CFIT software in Solarsoft.
Level 3 data products will be produced in the standard data pipeline, and the set of products will be determined by the SPICE consortium. It will be possible for users to run the pipeline, starting at level 1, with modified parameters, flatfields, etc. when desired.
The output format for Level 3 data will be fits files, with individual data products stored in separate extensions that may be read using standard fits software. Direct products from line fits (intensity/velocity/widths) will be viewable and modifiable using XCFIT.
Specialised routines for displaying secondary derived products such as temperature maps, etc., are not planned at this point.

* [[SPICE_DATA::create_l3_file|SPICE_DATA::create_l3_file]]
    ```
    spice_object->create_l3_file([window_index] [, approximated_slit=approximated_slit] [, no_fitting=no_fitting] [, no_widget=no_widget] )
    ```
* [[Description of a level 3 SPICE FITS file|level3_fits_file]]


## SPICE unspecific tools

* [[ANA2FITS|ana2fits]]
    * This procedures saves all information of one or more ANA structures into a FITS file. ANA structures are used in CFIT, CFit_BLOCK, XCFIT, XCFIT_BLOCK.
* [[FITS2ANA|fits2ana]]
    * This function reads a FITS file that was written by ANA2FITS and returns one or more ANA structures.


## For Developers

This repository includes a pre-commit git hook, that updates a specific line of each modified file with the current date and time. The line with this format will be edited:
```
; $Id: 2020-11-02 13:07 CET $
```
If the file you modified, does not contain this line yet, please add it, preferably append it to the procedure description at the beginning of the file. 

To make git aware of this hook, run this command after cloning the repository:
```
cd path_of_repository
git config --local core.hooksPath .githooks/
chmod +x .githooks/*
```
Git will then run the script _./githooks/pre-commit_ every time you commit something. This script will check each modified and staged file whether there is a line with the above format, and if yes, updates date and time and adds these changes to the commit.
