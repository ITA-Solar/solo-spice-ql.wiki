- current [[TO-DO|TO-DO]] list
- A more complete list of [[work done in 2022|Work-done-in-2022]]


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

- [x] check window size for spice_xcontrol_l23, too big on laptop -> adjust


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

- [x] ANA structure, gauss fits parameter names, change in mk_comp_gauss  
  - [x] Amplitude -> intensity
  - [x] Position -> velocity (if TRANS_B is not 0), lambda otherwise
    - [x] find out how to get velocity through xcfit_block
  - [x] Width -> width

- [x] Create method to make jpeg of each fit parameter
  - [x] jpeg file name: ......_WINNO_CMPNO_parameter.jpeg
  - [x] ........ = solo_L3_spice-n-sit_20210425T224556_V01_50331981-000
  - [x] drop WINNO for demonstration, and use window with CIII line

- [x] Write method to create l3 files and jpeg images
  - [x] Write a wrapper to create multiple l3 files and optionally images
  - [x] Write general tool to make images from l3 files

- [x] Add keyword PUNITnna, containing the unit of each parameter
- [x] Remove some unnecessary keywords: ANA_SRC, ANA_FILE, ANA_DEF, ANA_LABL, PVALnna
- [x] ANA_HIST should go into HISTORY
- [x] Rename some keywords:
  - [x] L2FILENA -> PGFILENA
  - [x] L2EXTNAM -> PGEXTNAM
  - [x] XDIMEXn -> XDIMXTn
- [x] CTYPE = PARAMETER

- [x] drop extensions
  - [x] 1. round: residuals
  - [x] 2. round: lambda, instead include WCS values to recalculate lambda (but lambda is still optional and if present has priority)
  - [x] 3. round: include, const, weights
    - [x] check when saving FITS file, whether they have default values, if not save in FITS file
  - [x] 4. round: data? link to level 2 file or create dummy data
- [x] level 2 keywords should be in data extension, not in results extension
- [x] May have to translate CMPTYPnn from and to IDL/FITS, see SOLARNET_Metadata_Recommendations_v1.6
  - [x] Need also translation back from FITS to IDL?
- [x] ANA_MISS can be removed, missing data should be NAN, translate on in/output (ceil(min(DATA)-1)


# SPICE_XCFIT_BLOCK
- [x] 1-exposure data needs to be displayed properly, implement show_result everywhere
- [x] remove data/result/residual_display_h but use instead sigrange from xtvscale


# WIKI pages

- [x] complete it
- [x] Add short recipes in README and link to them from the wiki
