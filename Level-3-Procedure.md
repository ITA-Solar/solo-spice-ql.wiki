# Level 3 FITS file creation procedure


- [Level 3 FITS file creation procedure](#level-3-fits-file-creation-procedure)
  * [Public wikipage](#public-wikipage)
  * [Overview of procedure](#overview-of-procedure)
  * [1: Preparing data cube](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#1-preparing-data-cube)
  * [2: Generating initial fit parameters (adef)](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#2-generating-initial-fit-parameters-adef)
  * [3: Create an ANA structure](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#3-create-an-ana-structure)
  * [4: Fitting parameters to data (optional)](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#4-fitting-parameters-to-data-optional)
  * [5: Calling XCFIT_BLOCK (optional)](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#5-calling-xcfit_block-optional)
  * [6: Create FITS headers](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#6-create-fits-headers)
  * [7: Write FITS file](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#7-write-fits-file)
  * [8: Move file to correct place](https://github.com/ITA-Solar/solo-spice-ql/wiki/level3_procedure#8-move-file-to-correct-place)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


This page gives a more detailed overview on how a SPICE level 3 FITS file is created.


## Public wikipage

I created a few wikipages about level 3 FITS files. They are all linked from this start page:

[[Description of a level 3 SPICE FITS file|Level-3-FITS-file]]


## Overview of procedure

```
spice_object->create_l3_file, window_index, approximated_slit=approximated_slit, no_fitting=no_fitting, no_widget=no_widget

  for iwindow=0,N_ELEMENTS(window_index)-1 do begin

    ana = self->mk_analysis(window_index[iwindow], no_masking=no_masking, approximated_slit=approximated_slit, $
                            position=position, velocity=velocity, /init_all_cubes, no_line_list=no_line_list, version=version_add, proc_find_line=proc_find_line)

    ana = spice_object->xcfit_block(window_index[iwindow], approximated_slit=approximated_slit, no_fitting=no_fitting, $
      no_widget=no_widget)
    if size(ana, /type) NE 8 then continue

    if iwindow gt 0 then extension=1 else extension=0

    headers = spice_ana2fitshdr(ana, header_l2=spice_object->get_header(window_index[iwindow], /string), $
      extension=extension, filename_l3=filename_l3, n_windows=N_ELEMENTS(window_index), $
      HISTORY=HISTORY, LAMBDA=LAMBDA, INPUT_DATA=INPUT_DATA, WEIGHTS=WEIGHTS, $
      FIT=FIT, RESULT=RESULT, RESIDUAL=RESIDUAL, INCLUDE=INCLUDE, $
      CONST=CONST, FILENAME_ANA=FILENAME_ANA, DATASOURCE=DATASOURCE, $
      DEFINITION=DEFINITION, MISSING=MISSING, LABEL=LABEL)

    if iwindow eq 0 then file = filepath(filename_l3, /tmp)

    writefits, file, RESULT, *headers[0], append=extension
    writefits, file, INPUT_DATA, *headers[1], /append
    writefits, file, LAMBDA, *headers[2], /append
    writefits, file, RESIDUAL, *headers[3], /append
    writefits, file, WEIGHTS, *headers[4], /append
    writefits, file, INCLUDE, *headers[5], /append
    writefits, file, CONST, *headers[6], /append

    d= readfits(file,h)

  endfor ; iwindow=0,N_ELEMENTS(window_index)-1

  spice_ingest, file, destination=destination, file_moved=file_moved, files_found=files_found, /force
```


## 1: Preparing data cube

The first thing to do before creating level 3 files, is to prepare the data cube, so that cfit_block can read it. This happens in the method [spice_data::xcfit_block](https://github.com/ITA-Solar/solo-spice-ql/blob/a0ec80d47fe1f1191752a76f0b9fc2a3959bd546/objects/spice_data__define.pro#L142) between **line 142 and 174**.

This involves transposing the data cube so that lambda is in the first dimension.


## 2: Generating initial fit parameters (adef)

First part : [spice_data::xcfit_block](https://github.com/ITA-Solar/solo-spice-ql/blob/a0ec80d47fe1f1191752a76f0b9fc2a3959bd546/objects/spice_data__define.pro#L176) between **line 176 and 182**. 

```
  detector = self->get_header_info('DETECTOR', window_index)
  widmin_pixels = (detector EQ 'SW') ? 7.8 : 9.4 ;; Fludra et al., A&A Volume 656, 2021
  widmin = widmin_pixels * self->get_header_info('CDELT3', window_index)
```


Second part : [generate_adef](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/utils/generate_adef.pro).

- Gauss peaks are estimated with procedure `gt_peaks`.
- Other parameters are calculated between line 50 and 75.
- procedure `mk_comp_poly` is used to create parameter components for fit.


## 3: Create an ANA structure

[spice_data::xcfit_block](https://github.com/ITA-Solar/solo-spice-ql/blob/a0ec80d47fe1f1191752a76f0b9fc2a3959bd546/objects/spice_data__define.pro#L188).

```
  ana = mk_analysis(LAMbda, DAta, WeighTS, adef, MISS, RESULT, RESIDual, INCLUDE, CONST)
```



## 4: Fitting parameters to data (optional)

This is done using cfit_block in [spice_data::xcfit_block](https://github.com/ITA-Solar/solo-spice-ql/blob/a0ec80d47fe1f1191752a76f0b9fc2a3959bd546/objects/spice_data__define.pro#L195).

```
  cfit_block, analysis=ana, quiet=quiet, /double, /x_face, smart=1
```


## 5: Calling XCFIT_BLOCK (optional)

The ANA structure is then used to call xcfit_block, where the user can inspect and edit the results.



## 6: Create FITS headers

The FITS headers are created in [spice_ana2fitshdr](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/utils/spice_ana2fitshdr.pro)

Most interesting is the first header, where all general information about the ANA and all fit components and parameters are stored as keywords.

[[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file---Extension-0-(Results)]]


## 7: Write FITS file

All 7 data cubes and their headers are then saved into a FITS file. At the end, there will be 7 extensions per window in the FITS file.


## 8: Move file to correct place

`Spice_ingest` is called to move the file into the SPICE_DATA/level3 directory.
