Source code: [SPICE_DATA::get_satellite_rotation](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1578)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
This method returns the S/C CCW roll relative to Solar north in degrees, taken from the header
keyword 'CROTA'.

# Syntax
`sat_rot = spice_object->get_satellite_rotation()`

# Return Value
Returns a number, the satellite rotation in degrees.
