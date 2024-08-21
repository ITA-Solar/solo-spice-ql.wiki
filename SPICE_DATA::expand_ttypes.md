Source code: [SPICE_DATA::expand_ttypes](https://github.com/ITA-Solar/solo-spice-ql/blob/ad98f20de6c82ec4205e170aec08351a7907e614/objects/spice_data__define.pro#L2736)

Class: [[SPICE_DATA|SPICE_DATA]]

# Description
This method returns the given list of TTYPES with the window tag added, where there exists one. A TTYPE that has more than one tag can be multiple times in the input list, but does not have to be. TTYPES that already have a window tag will not be changed. TTYPES that are not in the binary table will be excluded.

# Syntax
`ttypes = spice_object->expand_ttypes( ttypes_in [, column_indices=column_indices] [, extension_index=extension_index] )`

# Return Value
Returns a string array, containing the ttypes with possible tags.

# OPTIONAL INPUTS:
## extension_index
An integer, giving the index of the desired extension.

# OPTIONAL OUTPUTS:
## column_indices
An array of long integers, giving the indices of the output ttypes.