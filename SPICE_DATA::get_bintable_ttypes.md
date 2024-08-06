Source code: [SPICE_DATA::get_bintable_ttypes](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L2282)

Class: [[SPICE_DATA|SPICE_DATA]]

# Description
This method returns a list of column ttypes that can be found in the binary extension table.

# Syntax
`ttypes = spice_object->get_bintable_ttypes( [/include_window_tag] [, column_indices= column_indices] )`

# Return Value
Returns a string array, containing the ttypes of all columns in the binary extension table.

# Keywords
## include_window_tag
If set, then the ttypes will have the window tag included (e.g. 'RADCAL[NE VIII 770 (MERGED)]' instead of just 'RADCAL'). This will return one ttype per tag found.

# OPTIONAL OUTPUTS:
## column_indices
An array of long integers, giving the indices of the output ttypes.