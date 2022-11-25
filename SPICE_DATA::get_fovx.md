Source code: [SPICE_DATA::get_fovx](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1969)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns field-of-view (FOV) in solar x direction, in arcsec. 
To calculate the FOV, all x-coordinates of all pixels are computed, 
and the difference between the maximum and the minimum value is
defined as the FOV in x-direction.

# Syntax
`fovx = spice_object->get_fovx( window_index )`

# Return Value
Float array, FOV in arcsec.

# Arguments
## window_index
The index of the window.
