- Items that are done: [[TO-DO---done|TO-DO---done]]
- A more complete list of [[work done in 2022|Work-done-in-2022]]

# SPICE_XCFIT_BLOCK

# SPICE_DATA object

## method mk_analysis
- [ ] look at initial value of fit components, make it more efficient, possibly use moments


## General
- [ ] change window_index to extension_number


# Level 3 creation (PRIORITY)
- [ ] Do NOT assume extension number, always check extension name
- [ ] add keyword output_filename
  - [x] added instead keyword top_dir. I do not want to change the filenames if possible
- [ ] line fitting:
  - [ ] check results, i.e. residuals
  - [ ] may hav to implement some peak searching in addition to predefined lines
- [x] May have to translate CMPTYPnn from and to IDL/FITS, see SOLARNET_Metadata_Recommendations_v1.6
  - [ ] Need also translation back from FITS to IDL?
- [ ] ANA_MISS can be removed, missing data should be NAN, translate on in/output (ceil(min(DATA)-1)
- [ ] Add all P-related keywords to all extensions
- [x] SOLARNET = 0.5 or 1. 
  - [ ] check comment of keyword
- [x] OBS_HDU = 2 (signals that the HDU contains SOLARNET Type P data
  - [ ] check comment of keyword
- [ ] constant mask extension may be optional


# Pointing in SPICE FITS files
- [ ] corrections in extension, use them
  - [ ] not done in this way, wait


# WIKI pages
- [ ] keep it updated


# General
- [ ] Review routines for inclusion in prits_tools (or other prits_xxx classes):
  - [ ] spice_*
  - [ ] sdc_*

- [ ] create .sav file for catalog + .json

- [ ] make it possible to view movies using ximovie (e.g. in xwhisker, xdetector and/or directly in object)
- [ ] implement calibration in object and/or getwindata
- [ ] get some numbers for gain, yield and dark current for error calculation in getwindata
- [ ] check position keywords for axis, when those are displayed in pixels (PXBEGx, PXENDx)
- [ ] check for windows with binned data, including Intensity windows
