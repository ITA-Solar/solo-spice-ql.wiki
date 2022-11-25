Source code: [SPICE_DATA::get_header](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1372)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
This method returns the header of the given extension, either as a string array or as a structure.

# Syntax
`header = spice_object->get_header( extension_index [, /lower_dumbbell] [, /upper_dumbbell] [, /structure] )`

# Return Value
Returns the header as a string array or a structure.

# Arguments
## extension_index
The index of the extension for which the header should be returned.
This index will be ignored if either LOWER_DUMBBELL or UPPER_DUMBBELL is set.

# Keywords
## lower_dumbbell
If set, the header of the lower dumbbell will be returned.
## upper_dumbbell
If set, the header of the upper dumbbell will be returned.
## structure
If set, the header will be returned as a structure instead of a string array.
