# SPICE_DATA::xcfit_block

This routine calls xcfit_block with the data of the chosen window. The data is arranged so that xcfit_block can read it. The routine also estimates the positions of the main peaks and fits those to the data by calling cfit_block. This may take a while. After that, the xcfit_block routine is called with the data and the fit. After exiting xcfit_block by using the 'Exit' button, the routine returns the analysis structure.

## Syntax
`ana = spice_object->xcfit_block([window_index] [, approximated_slit=approximated_slit] [, no_fitting=no_fitting] [, no_widget=no_widget] )`

## Return Value
An analysis structure, which contains handles to the different data cubes, see also documentation of cfit, xcfit, cfit_block and xcfit_block.

## Arguments
### window_index
A scalar integer, giving the index of the window to be analysed. Default is 0.

## Keywords
### approximated_slit
If set, routine uses a fixed (conservative) value for the slit range, i.e. does not estimate the slit length based on the position of the dumbbells.
### no_fitting
If set, fitting won't be computed. This can still be done manually in xcfit_block.
### no_widget
If set, xcfit_block will not be called.