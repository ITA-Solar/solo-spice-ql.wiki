# Description
This function returns the binning factor in spatial y-direction. If window_index is not provided a vector with binning factors for all windows is returned.

# Syntax
`resolution = spice_object-> get_resolution( window_index [, pixels] [, /x] [, /y] [, /lambda] [, /time] )`

# Return value
This function returns either a number or a number array, depending on input.

# Arguments
## window_index
The index of the window, scalar or a vector
