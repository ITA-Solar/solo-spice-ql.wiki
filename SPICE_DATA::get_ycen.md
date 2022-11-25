Source code: [SPICE_DATA::get_ycen](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1945)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns YCEN in arcsec. This method returns the value of the keyword CRVAL2.
YCEN is the coordinate of the pixel in the middle of the detector.

# Syntax
`ycen = spice_object->get_ycen( window_index )`

# Return Value
Float array, coordinate in arcsec.

# Arguments
## window_index
The index of the window.
