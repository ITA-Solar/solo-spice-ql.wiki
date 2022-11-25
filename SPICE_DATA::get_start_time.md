Source code: [SPICE_DATA::get_start_time](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1463)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
This method returns the start date and time of observation in UTC format, taken from the 
header keyword 'DATE-BEG'. This is an empty string if the keyword does not exist.

# Syntax
`start_time = spice_object->get_start_time()`

# Return Value
Returns a string, the start date and time.
