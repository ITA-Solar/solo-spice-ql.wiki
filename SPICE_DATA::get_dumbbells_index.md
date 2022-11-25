Source code: [SPICE_DATA::get_dumbbells_index](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L2254)

Class: [[SPICE_DATA|SPICE_DATA]]

# Description
Returns the indices of the windows that contain the dumbbells 2-element vector, or scalar if /lower or /upper is set.

# Syntax
`dumbbells = spice_object->get_dumbbells_index( [/lower] [, /upper] )`

# Return Value
2-element vector, or scalar if /lower or /upper is set. Indices of the dumbbell windows.

# Keywords
## lower
If set, only returns the index of the lower dumbbell.
## upper
If set, only returns the index of the upper dumbbell.