Source code: [SPICE_DATA::get_lambda_vector](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1857)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns a vector containing the coordinates (wavelength) for each pixel 
in the third dimension, either the actual size of the selected window or the full CCD size.

# Syntax
`lambda_coords = spice_object->get_lambda_vector( window [, x=x] [, y=y] [, time=time] [, /full_ccd] )`

# Return Value
Float array, coordinates in nm.

# Arguments
## window
The index or name of the window.

# OPTIONAL INPUTS
## x
The index of the x-coordinate of the pixel, default is the middle of the window
## y
The index of the y-coordinate of the pixel, default is the middle of the window
## time
The index of the time coordinate of the pixel, default is the middle of the window

# Keywords
## full_ccd
If set, a vector of size CCD-size[1] is returned with coordinate values
for the whole detector. The data is then debinned.