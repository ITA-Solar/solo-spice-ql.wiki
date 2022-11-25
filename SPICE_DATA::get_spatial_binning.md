Source code: [SPICE_DATA::get_spatial_binning](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L2122)

Class: [[SPICE_DATA|SPICE_DATA]]

# Description
This function returns the binning factor in spatial y-direction. If window_index is not provided a vector with binning factors for all windows is returned.

# Syntax
`resolution = spice_object->get_spatial_binning( [window_index] )`

# Return value
This function returns either a number or a number array, depending on input.

# Arguments
## window_index
The index of the window, scalar or a vector
