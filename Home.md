# SPICE Quicklook and Data Analysis Software

- [Quicklook Software](#quicklook-software)
- [Data Analysis Software](#data-analysis-software)
- [General Utilities](#general-utilities)
- [SPICE Data Object](#spice-data-object)
- [File Management Utilities](#file-management-utilities)
- [For Developers](#for-developers)


## Quicklook Software

All quicklook software can be accessed through the GUI [[SPICE_XFILES|spice_xfiles]]. You can call it using this command:
```
IDL> spice_xfiles
```
This will open a window, which lets you search your local hard disk for spice files. Selecting a file will call [[SPICE_XCONTROL|spice_xcontrol]], which in turn opens a new window. In this window you'll get an overview of the content of the selected FITS file, and you can access the different quicklook software, which are:

* [[SPICE_XDETECTOR|spice_xdetector]]: This tool displays the windows superimposed on the whole SPICE detector.
* [[SPICE_RASTER_BROWSER|spice_raster_browser]]: This routine is used to browse 3D SPICE data-cubes.
* [[SPICE_XRASTER|spice_xraster]]: This tool displays all exposures of the selected windows in a row.
* [[SPICE_XWHISKER|spice_xwhisker]]: This tool is used to display 2-D spectroscopic data as whisker plots (images), i.e. Intensity[wavelength, y]. FITS file must contain more than one exposure.
* [[SPICE_XMAP|spice_xmap]]: This tool is used to display 2-D (or higher) data. FITS file must contain more than one exposure.


## Data Analysis Software

Coming soon:
* SPICE wrapper for xcfit
* “Masking” - averaging spectra over spatial regions (à la eis_mask_spectrum/pixel_mask_gui)


## General Utilities

* [[SPICE_GETWINDATA|spice_getwindata]]: This routine returns the SPICE data structure for one spectral window. The format is chosen to copy the Hinode/EIS routine EIS_GETWINDATA.


## SPICE Data Object

We defined a SPICE data object, called [[SPICE_DATA|spice_data]], which can be initiated with a SPICE FITS file. This object contains many methods to handle the data and the header contained in the given FITS file. It can be created using this command:
```
IDL> obj = obj_new('spice_data', spice_file)
IDL> obj->help
```
The second line will print out all available methods of the object.

Alternatively, the object can be created using the function [[SPICE_OBJECT|spice_object]]:
```
IDL> obj = spice_object(spice_file)
IDL> obj->help
```


## File Management Utilities

There are several useful tools to manage SPICE files:
* [[SPICE_INGEST|spice_ingest]]: This tool will move your downloaded SPICE FITS files to the appropriate location in your $SPICE_DATA path.
* [[SPICE_INGEST_REORDER|spice_ingest_reorder]]: This routine can be used to reorder your SPICE files.
* [[SPICE_FIND_FILE|spice_find_file]]: This program is also used by [[SPICE_XFILES|spice_xfiles]]. It is a very flexible tool to search for files on your local hard drive.
* [[SPICE_CAT|spice_cat]]: This program allows filtering/sorting/selection of the contents in spice_catalog.txt which contains information about all available (not necessarily locally) SPICE FITS files.
* [[SPICE_GEN_CAT|spice_gen_cat]]: This program creates a file called spice_catalog.txt in the $SPICE_DATA/ directory (but other paths can be specified), with various information on the content of the files found in the directory hierarchy below that path.
* [[SPICE_FILE2INFO|spice_file2info]]: This routine takes as input a SPICE filename (or list of files) and extracts information from the filename.
* [[SPICE_REMOVE_OLD_FILES|spice_remove_old_files]]: Remove earlier versions of SPICE fits files.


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
