Source code: [SPICE_DATA::get_xcen](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L1921)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
Returns XCEN in arcsec. This method returns the value of the keyword CRVAL1.
XCEN is the coordinate of the pixel in the middle of the detector.

# Syntax
`xcen = spice_object->get_xcen( window_index )`

# Return Value
Float array, coordinate in arcsec.

# Arguments
## window_index
The index of the window.
