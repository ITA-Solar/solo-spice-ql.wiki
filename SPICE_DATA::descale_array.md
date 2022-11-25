Source code: [SPICE_DATA::descale_array](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1139)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Descales the array, using BSCALE and BZERO keywords in the header.
If you get the data from this object via get_window_data() while
setting the keyword 'noload', you will have to call this method yourself.

# Syntax
`array = spice_object->descale_array( array, window_index )`

# Return Value
Returns the descaled array (=array * bscale + bzero).

# Arguments
## array
A numeric array, which is returned by [[SPICE_DATA::get_window_data|SPICE_DATA::get_window_data]].
## window_index
The index of the window this array belongs to.
