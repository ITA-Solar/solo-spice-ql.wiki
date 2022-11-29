Items that are done: [[TO-DO---done|TO-DO---done]]

# SPICE_DATA object

## method get_header

- ~~make string array default output, change the switch to struct~~
- ~~read in all headers, not only for the windows~~


## method get_header_keyword

- ~~use fxpar instead of structure~~


## method mk_analysis

- ~~init_all_cubes: do not initialise with value zero, but with initial value of parameters, and missing for Chi^2~~
- look at initial value of fit components, make it more efficient, possibly use moments


## General

- change window_index to extension_number
- ~~make sure changed keywords are backwards-compatible. If not, keep old one, and add warning~~


# SPICE_XFILES

- ~~create an interface for level 3 files, before opening it in xcfit_block~~
  - ~~user should not save in official directory~~
- ~~create level2/3 control window (overview of the content of level 2/3 file and create/open windows)~~
  - ~~official l3 should not be editable~~
  - ~~let user copy windows from official to user version~~
  - ~~do not show 'other' version, but show 'other' in 3rd column if necessary~~
- ~~add a filter for studytyp and purpose and slit_wid~~
- ~~incorporate somehow $SPICE_DATA/user/~~


# SPICE_XCONTROL

- ~~add a button to create a level 3 file, check if it already exists, and open the old one if desired~~
  - ~~button exists now, but needs to have more options etc...~~
- ~~add mask_regions_outside_slit on/off in xcontrol and call this function before calling a ql software.~~  
  ~~Or possibly add this toggle in the ql software, so that the user can toggle while looking at it. Now masking is by default on, except on xdetector.~~


# Level 3 creation (PRIORITY)

- ~~clean up method xcfit_block (several methods)~~
- ~~rename create_l3 -> create_l3_file~~
- add keyword output_filename
  - ~~added instead keyword top_dir~~ I do not want to change the filenames if possible
- ~~save files in $SPICE_DATA/user/level3/…~~
- ~~create method mk_analysis which returns ana.~~
- ~~delete  RESULT, RESIDual, INCLUDE, CONST in call to mk_analysis~~
- ~~rename some keywords, see [[here|Level-3-FITS-file---Extension-0-(Results)_new]]~~
- ~~data cube should be the original data cube, i.e. same rekkefølge~~
  - ~~reading the level 3 FITS file needs to retransform the data cube, according to XDIMTYnn keyword(s)~~

- ~~ANA structure, gauss fits parameter names, change in mk_comp_gauss~~  
  - ~~Amplitude -> intensity~~
  - ~~Position -> velocity (if TRANS_B is not 0), lambda otherwise~~
    - ~~find out how to get velocity through xcfit_block~~
  - ~~Width -> width~~

- ~~Create method to make jpeg of each fit parameter~~
  - ~~jpeg file name: ......_WINNO_CMPNO_parameter.jpeg~~
  - ~~........ = solo_L3_spice-n-sit_20210425T224556_V01_50331981-000~~
  - ~~drop WINNO for demonstration, and use window with CIII line~~

- ~~Write method to create l3 files and jpeg images~~
  - ~~Write a wrapper to create multiple l3 files and optionally images~~
  - ~~Write general tool to make images from l3 files~~

- line fitting:
  - check results, i.e. residuals
  - may hav to implement some peak searching in addition to predefined lines

# Pointing in SPICE FITS files

- corrections in extension, use them
  - not done in this way, wait


# WIKI pages

- complete it
- Add short recipes in README and link to them from the wiki


# General

- Review routines for inclusion in prits_tools (or other prits_xxx classes):
  - spice_*
  - sdc_*

- create .sav file for catalog + .json

- make it possible to view movies using ximovie (e.g. in xwhisker, xdetector and/or directly in object)
- implement calibration in object and/or getwindata
- get some numbers for gain, yield and dark current for error calculation in getwindata
- check position keywords for axis, when those are displayed in pixels (PXBEGx, PXENDx)
- check for windows with binned data, including Intensity windows
