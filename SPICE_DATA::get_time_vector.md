Source code: [SPICE_DATA::get_time_vector](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1891)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns a vector containing the coordinates (time) for each pixel 
in the fourth dimension.

# Syntax
`time_coords = spice_object->get_time_vector( window_index )`

# Return Value
Float array, coordinates in seconds.

# Arguments
## window_index
The index of the window.
