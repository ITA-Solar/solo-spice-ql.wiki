# SPICE_DATA object

## method get_header

- make string array default output, change switch to struct

## General

- change window_index to extension_number


# SPICE_XFILES

- add a button to create a level 3 file, check if it already exists, and open the old one if desired
- create an interface for level 3 files, before opening it in xcfit_block
- create level2/3 control window (overview of the content of level 2/3 file and create/open windows)
- add filter for studytyp and purpose and slit_wid


# SPICE_XCONTROL

- add mask_regions_outside_slit on/off in xcontrol and call this function before calling a ql software






# General

- create .sav file for catalog + .json

- make it possible to view movies using ximovie (e.g. in xwhisker, xdetector and/or directly in object)
- implement calibration in object and/or getwindata
- get some numbers for gain, yield and dark current for error calculation in getwindata
- check position keywords for axis, when those are displayed in pixels (PXBEGx, PXENDx)
- check for windows with binned data, including Intensity windows
