Source code: [SPICE_DATA::get_end_time](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1479)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
This method returns the end date and time of observation in UTC format, taken from the 
header keyword 'DATE-END'. This is an empty string if the keyword does not exist.

# Syntax
`end_time = spice_object->get_end_time()`

# Return Value
Returns a string, the end date and time.
