- Items that are done: [[TO-DO---done|TO-DO---done]]
- A more complete list of [[work done in 2022|Work-done-in-2022]]

# SPICE_XCFIT_BLOCK
- [x] 1-exposure data needs to be displayed properly, implement show_result everywhere
- [x] remove data/result/residual_display_h but use instead sigrange from xtvscale

# SPICE_DATA object

## method mk_analysis
- [ ] look at initial value of fit components, make it more efficient, possibly use moments


## General
- [ ] change window_index to extension_number


# Level 3 creation (PRIORITY)
- [x] drop extensions
  - [x] 1. round: residuals
  - [x] 2. round: lambda, instead include WCS values to recalculate lambda (but lambda is still optional and if present has priority)
  - [x] 3. round: include, const, weights
    - [x] check when saving FITS file, whether they have default values, if not save in FITS file
  - [x] 4. round: data? link to level 2 file or create dummy data
- [x] level 2 keywords should be in data extension, not in results extension
- [ ] Do NOT assume extension number, always check extension name
- [x] check window size for spice_xcontrol_l23, too big on laptop -> adjust
- [ ] add keyword output_filename
  - [x] added instead keyword top_dir. I do not want to change the filenames if possible
- [ ] line fitting:
  - [ ] check results, i.e. residuals
  - [ ] may hav to implement some peak searching in addition to predefined lines
- [x] May have to translate CMPTYPnn from and to IDL/FITS, see SOLARNET_Metadata_Recommendations_v1.6
  - [ ] Need also translation back from FITS to IDL?
- [x] Add keyword PUNITnna, containing the unit of each parameter
- [x] Remove some unnecessary keywords: ANA_SRC, ANA_FILE, ANA_DEF, ANA_LABL, PVALnna
- [ ] ANA_MISS can be removed, missing data should be NAN, translate on in/output (ceil(min(DATA)-1)
- [x] ANA_HIST should go into HISTORY
- [x] Rename some keywords:
  - [x] L2FILENA -> PGFILENA
  - [x] L2EXTNAM -> PGEXTNAM
  - [x] XDIMEXn -> XDIMXTn
- [ ] Add all P-related keywords to all extensions
- [x] SOLARNET = 0.5 or 1. 
  - [ ] check comment of keyword
- [x] OBS_HDU = 2 (signals that the HDU contains SOLARNET Type P data
  - [ ] check comment of keyword
- [x] CTYPE = PARAMETER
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
