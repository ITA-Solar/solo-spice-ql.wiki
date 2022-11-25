Source code: [SPICE_DATA::get_missing_value](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1594)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
This method returns the value for missing pixels, taken from the header
keyword 'BLANK'. For level 2 SPICE FITS files, this value is set to NAN.

# Syntax
`missing_value = spice_object->get_missing_value()`

# Return Value
Returns a number, the value for missing pixels.
