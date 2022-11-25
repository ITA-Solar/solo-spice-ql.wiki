Source code: [SPICE_DATA::get_instr_y_vector](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1822)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns a vector containing the coordinates (instrument y-direction) for each pixel 
in the second dimension, either the actual size of the selected window or the full CCD size.

# Syntax
`inst_y_coords = spice_object->get_instr_y_vector( window_index [, /full_ccd] )`

# Return Value
Float array, coordinates in arcsec.

# Arguments
## window_index
The index of the window.

# Keywords
## full_ccd
If set, a vector of size CCD-size[1] is returned with coordinate values
for the whole detector.