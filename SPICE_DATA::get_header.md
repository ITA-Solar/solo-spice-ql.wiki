This method returns the header of the given window, either as a string array or as a structure.

# Syntax
`header = spice_object->get_header( window_index [, /lower_dumbbell] [, /upper_dumbbell] [, /structure] )`

# Return Value
Returns either the scalar keyword value, the MISSING_VALUE if provided or !NULL otherwise.

# Arguments
## window_index
The index of the window for which the header should be returned.
This index will be ignored if either LOWER_DUMBBELL or UPPER_DUMBBELL is set.

# Keywords
## lower_dumbbell
If set, the header of the lower dumbbell will be returned.
## upper_dumbbell
If set, the header of the upper dumbbell will be returned.
## structure
If set, the header will be returned as a structure instead of a string array.
