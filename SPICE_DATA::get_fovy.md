# Description
Returns field-of-view (FOV) in solar y direction, in arcsec. 
To calculate the FOV, all y-coordinates of all pixels are computed, 
and the difference between the maximum and the minimum value is
defined as the FOV in y-direction.

# Syntax
`fovy = spice_object->get_fovy( window_index )`

# Return Value
Float array, FOV in arcsec.

# Arguments
## window_index
The index of the window.
