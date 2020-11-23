# SPICE Quicklook and Data Analysis Software

- [Quicklook Software](#quicklook-software)
- [File Management Utilities](#file-management-utilities)
- [For Developers](#for-developers)

## Quicklook Software

All quicklook software can be accessed through the GUI [[SPICE_XFILES|spice_xfiles]]. You can call it using this command:

`IDL> spice_xfiles`

This will open a window, which lets you search your local hard disk for spice files. Selecting a file will call [[SPICE_XCONTROL|spice_xcontrol]], which in turn opens a new window. In this window you'll get an overview of the content of the selected FITS file, and you can access the different quicklook software, which are:

* [[SPICE_XDETECTOR|spice_xdetector]]: This tool displays the windows superimposed on the whole SPICE detector.
* [[SPICE_RASTER_BROWSER|spice_raster_browser]]: This routine is used to browse 3D SPICE data-cubes.
* [[SPICE_XRASTER|spice_xraster]]: This tool displays all exposures of the selected windows in a row.
* [[SPICE_XWHISKER|spice_xwhisker]]: Only available if FITS file contains more than one exposure. This too is used to display 2-D spectroscopic data as whisker plots (images), i.e. Intensity[wavelength, y].
* [[SPICE_XMAP|spice_xmap]]: Only available if FITS file contains more than one exposure. This tool is used to display 2-D (or higher) data.


## File Management Utilities

[[SPICE_INGEST|spice_ingest]]
[[SPICE_FIND_FILE|spice_find_file]]
[[SPICE_CAT|spice_cat]]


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
