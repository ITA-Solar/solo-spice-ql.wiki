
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
- add mask_regions_outside_slit on/off in xcontrol and call this function before calling a ql software.  
  Or possibly add this toggle in the ql software, so that the user can toggle while looking at it. Now masking is by default on, except on xdetector.


# Level 3 creation (PRIORITY)

- ~~clean up method xcfit_block (several methods)~~
- ~~rename create_l3 -> create_l3_file~~
- add keyword output_filename
  - ~~added instead keyword top_dir~~ I do not want to change the filenames if possible
- ~~save files in $SPICE_DATA/user/level3/…~~
- ~~create method mk_analysis which returns ana.~~
- ~~delete  RESULT, RESIDual, INCLUDE, CONST in call to mk_analysis~~
- ~~rename some keywords, see [[here|level3_fits_file_ext0_new]]~~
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


# Pointing in SPICE FITS files

- corrections in extension, use them
  - not done in this way, wait


# WIKI pages

- complete it
- Add short recipes in README and link to them from the wiki


# General

- create .sav file for catalog + .json

- make it possible to view movies using ximovie (e.g. in xwhisker, xdetector and/or directly in object)
- implement calibration in object and/or getwindata
- get some numbers for gain, yield and dark current for error calculation in getwindata
- check position keywords for axis, when those are displayed in pixels (PXBEGx, PXENDx)
- check for windows with binned data, including Intensity windows




# Done

## Diverse changes
https://github.com/ITA-Solar/solo-spice-ql/pull/46
- Replaces LOAD keyword with NOLOAD in spice_data::get_window_data
- Loading the data is now the default. I don't think that anyone wants to use the link to the data, as it was in IRIS. It doesn't work the same way for 4D data as for 3D data.
- Replaces NO_SLIT keyword with NO_MASKING in spice_data::xcfit_block, spice_data::get_window_data and spice_getwindata
- Masking the data is now default, i.e. removing pixels from dumbbell, so that slit only remains, when getting the data
- Adds new method spice_data::transform_data_for_ana
- Adds new method spice_data::mk_analysis, which returns an ANA with an initial adef (fit components)
- Cleans up methods spice_data::xcfit_block and spice_data::create_l3, and makes use of spice_data::mk_analysis in those two.
- Renames method spice_data::create_l3 to spice_data::create_l3_file
- Adds a temporary spice_mk_comp_gauss in which parameter names have been changed to intensity, velocity/lambda, width
- Defaults gauss fits to be represented as velocity, adds keywords velocity and position to generate_adef
- Makes string array the default output of spice_data::get_header, instead of structure
- Adds initial ad-hoc solutions to create level 3 files and images in spice_generate_l3 and spice_create_level3_jpeg_presentation
- Adds more general procedure which creates level 3 images, and takes a level 3 file as input, spice_create_l3_images


## Changes l3 FITS keywords
https://github.com/ITA-Solar/solo-spice-ql/pull/50
- Changes extension names
- Original data is now saved into FITS file instead of transformed data cube
- fits2ana uses new keywords and retransforms data

## Diverse changes 2
https://github.com/ITA-Solar/solo-spice-ql/pull/55
- Moves code from spice_create_l3_file.pro into method with same name in spice_data__define.pro and deletes spice_create_l3_file.pro

## Diverse changes 3
directly into the develop branch
- Changes keyword 'nodescale' to 'noscale', for consistecy's sake with other, older code
- Removes keyword 'noload'
- Loads data directly, all assoc things removed. This should make it compatible with compressed FITS files.
- Load all extensions and their headers, not only data windows
- Adds method 'get_number_extensions'
- get_header method returns now also headers that are not data windows
- Adds method 'check_extension_index'
- 'get_header_keyword' now uses fxpar
- Fits files can now be moved to the $SPICE_DATA/user/ directory. This is the default, if l3 files are generated via the SPICE_DATA object
- spice_find_file and spice_xfiles have been adapted to include the user directory
- SPICE_DATA, SPICE_XFILES and SPICE_GEN_CAT can now also read gz files
- SPICE_CAT now reads .sav file, if it doesn't exist, it creates it from the .csv file
- SLIT_WID is now also shown in spice_xfiles
- SPICE_XFILES has now new filters to be applied to found files (PURPOSE, STUDYTYP, SLIT_WID)
- mk_analysis initialises result cube now with initial parameter values, instead of zero
- Adds top_dir keyword to spice_ingest and SPICE_DATA::create_l3_file, that allows moving, saving files to a user-defined directory
- Create new GUI 'SPICE_XCONTROL_L23', which shows an overview of a level 2 and its level 3 files, lets user create level 3 files
- Create new GUI 'SPICE_CREATE_L3_WIDGET' to let user choose different options when creating a level 3 file
- Create new GUI 'SPICE_OVERWRITE_L3_FILE' which pops up when user tries to overwrite level 3 file, lets user open xcontrol_l23
- SPICE_XFILES and SPICE_XCONTROL use now the new GUIs