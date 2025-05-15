Source code: [SPICE_DATA::get_instr_x_vector](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1794)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns a vector containing the coordinates (instrument x-direction) for each pixel 
in the first dimension.

# Syntax
`instr_x_coords = spice_object->get_instr_x_vector( window [, y=y] [, lambda=lambda] [, time=time] [, /diff_rot] [, /auto_diff_rot] )`

# Return Value
Float array, coordinates in arcsec.

# Arguments
## window
The index or name of the window.

# Optional Inputs
## y
The index of the y-coordinate of the pixel, default is the middle of the window
## lambda
The index of the wavelength coordinate of the pixel, default is the middle of the window
## time
The index of the time coordinate of the pixel, default is the middle of the window

# KEYWORDS
## diff_rot
If set, applies the differential rotation correction to the x- and y-coordinates
using spice_diff_rot_coord.
If this keyword is set, then y, lambda and time provided must be within
the actual data volume.
It is not recommended to set this keyword if the ROT_COMP=1 in the header of this window.
## auto_diff_rot
If set, and the keyword ROT_COMP=1 in the header of this window,
then the keyword DIFF_ROT is set.

