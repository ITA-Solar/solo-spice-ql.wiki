# SPICE_DATA::create_l3

This routine creates a level 3 FITS file for the chosen window(s). The data is arranged so that cfit_block can read it. The routine estimates the positions of the main peaks and fits those to the data by calling cfit_block. This may take a while. After that, the xcfit_block routine is called with the data and the fit, where one can view the result and make adjustments to the fit. After exiting xcfit_block by using the 'Exit' button, the routine saves the fits into a level 3 FITS file and moves this file into the $SPICE_DATA directory.

## Syntax
`spice_object->create_l3([window_index] [, approximated_slit=approximated_slit] [, no_fitting=no_fitting] [, no_widget=no_widget] )`

## Return Value
A FITS file under $SPICE_DATA/level3/

## Arguments
### window_index
A scalar integer or an array of integers, giving the index/indices of the window(s) to be analysed. Default is all windows.

## Keywords
### approximated_slit
If set, routine uses a fixed (conservative) value for the slit range, i.e. does not estimate the slit length based on the position of the dumbbells.
### no_fitting
If set, fitting won't be computed. This can still be done manually in xcfit_block.
### no_widget
If set, xcfit_block will not be called.
