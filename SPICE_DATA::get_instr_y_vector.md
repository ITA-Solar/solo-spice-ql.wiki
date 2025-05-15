Source code: [SPICE_DATA::get_instr_y_vector](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1822)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns a vector containing the coordinates (instrument y-direction) for each pixel 
in the second dimension, either the actual size of the selected window or the full CCD size.

# Syntax
`instr_y_coords = spice_object->get_instr_y_vector( window [, x=x] [, lambda=lambda] [, time=time] [, /diff_rot] [, auto_diff_rot] [, /full_ccd] )`

# Return Value
Float array, coordinates in arcsec.

# Arguments
## window
The index or name of the window.

# OPTIONAL INPUTS:
## x
The index of the x-coordinate of the pixel, default is the middle of the window
## lambda
The index of the wavelength coordinate of the pixel, default is the middle of the window
## time
The index of the time coordinate of the pixel, default is the middle of the window


# Keywords
##  diff_rot
If set, applies the differential rotation correction to the x- and y-coordinates
using spice_diff_rot_coord.
If this keyword is set, then x, lambda and time provided must be within
the actual data volume.
It is not recommended to set this keyword if the ROT_COMP=1 in the header of this window.
## auto_diff_rot
If set, and the keyword ROT_COMP=1 in the header of this window,
then the keyword DIFF_ROT is set.
## full_ccd
If set, a vector of size CCD-size[1] is returned with coordinate values
for the whole detector. The data is then debinned. This may give wrong results if
diff_rot is also set.