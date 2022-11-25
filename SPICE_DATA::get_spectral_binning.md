Source code: [SPICE_DATA::get_spectral_binning](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L2147)

Class: [[SPICE_DATA|SPICE_DATA]]

# Description
This function returns the binning factor in spectral direction. If window_index is not provided a vector with binning factors for all windows is returned.

# Syntax
`binning = spice_object->get_spectral_binning( [window_index] )`

# Return value
This function returns either a number or a number array, depending on input.

# Arguments
## window_index
The index of the window, scalar or a vector
