Source code: [SPICE_DATA::get_number_y_pixels](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1709)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns the number of pixels in y in the window, or if window_index
is not provided, a vector containing the numbers of pixels in y
for each window

# Syntax
`n_exp = spice_object->get_number_y_pixels( [window_index] )`

# Return Value
Number or number array.

# Arguments
## window_index
Optional. Scalar index of a window. 
