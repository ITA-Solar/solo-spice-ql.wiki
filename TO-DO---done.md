current [[TO-DO|TO-DO]] list


# SPICE_DATA object

## method get_header
- [x] make string array default output, change the switch to struct
- [x] read in all headers, not only for the windows


## method get_header_keyword
- [x] use fxpar instead of structure


## method mk_analysis
- [x] init_all_cubes: do not initialise with value zero, but with initial value of parameters, and missing for Chi^2## method mk_analysis


## General
- [x] make sure changed keywords are backwards-compatible. If not, keep old one, and add warning


# SPICE_XFILES
- [x] create an interface for level 3 files, before opening it in xcfit_block
  - [x] user should not save in official directory
- [x] create level2/3 control window (overview of the content of level 2/3 file and create/open windows)
  - [x] official l3 should not be editable
  - [x] let user copy windows from official to user version
  - [x] do not show 'other' version, but show 'other' in 3rd column if necessary
- [x] add a filter for studytyp and purpose and slit_wid
- [x] incorporate somehow $SPICE_DATA/user/


# SPICE_XCONTROL
- [x] add a button to create a level 3 file, check if it already exists, and open the old one if desired
  - [x] button exists now, but needs to have more options etc...
- [x] add mask_regions_outside_slit on/off in xcontrol and call this function before calling a ql software.~~
  - [x] Or possibly add this toggle in the ql software, so that the user can toggle while looking at it. Now masking is by default on, except on xdetector.


# Level 3 creation (PRIORITY)
- [x] clean up method xcfit_block (several methods)
- [x] rename create_l3 -> create_l3_file
- [ ] add keyword output_filename
  - [x] added instead keyword top_dir. I do not want to change the filenames if possible
- [x] save files in $SPICE_DATA/user/level3/…
- [x] create method mk_analysis which returns ana.
- [x] delete  RESULT, RESIDual, INCLUDE, CONST in call to mk_analysis
- [x] rename some keywords, see [[here|Level-3-FITS-file---Extension-0-(Results)_new]]
- [x] data cube should be the original data cube, i.e. same rekkefølge
  - [x] reading the level 3 FITS file needs to retransform the data cube, according to XDIMTYnn keyword(s)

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
