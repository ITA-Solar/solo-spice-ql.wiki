Source code: [SPICE_DATA::get_window_data](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L981)

Class: [[SPICE_DATA| SPICE_DATA]]

# Description
This method returns the data of the specified window. If 'noload' keyword is set, 
the function returns a link to the array in the file, otherwise a copy of the array. 
Pixels below and above the slit are set to NaN in the returned array, except if 
either 'noload' or 'no_masking' is set.

# Syntax
`data = spice_object->get_window_data( window_index [, /noload] [, /noscale] [, /no_masking] 
[, /approximated_slit] [, /debug_plot] )`

# Return Value
Returns either the data of the window as an array or a link to the data.

# Arguments
## window_index
The index of the desired window.

# Keywords
## noload
If set, the data is NOT read from the file and returned as an array, 
instead a link to the data is returned.
## noscale
If present and non-zero, then the output data will not be
scaled using the optional BSCALE and BZERO keywords in the 
FITS header.   Default is to scale.
## no_masking
If set, then [[SPICE_DATA::mask_regions_outside_slit|SPICE_DATA::mask_regions_outside_slit]] will NOT be called on the data.
This procedure masks any y regions in a narrow slit data cube that don't contain
slit data, i.e. pixels with contributions from parts of the
detector that lie above/below the dumbbells,
in the gap between the slit ends and the dumbbells, and the
dumbbell regions themselves. The masking procedure is not called for wide-slit
observations or if window_index corresponds to a regular
dumbbell extension or if NOLOAD has been set.
## approximated_slit
If set, routine uses a fixed (conservative) value for the slit range, 
i.e. does not estimate the slit length based on the position of the dumbbells.
The keyword is ignored if NO_MASKING is set.
## debug_plot
If set, make plots to illustrate which part of the window is being masked.
This keyword is ignored if NO_MASKING is set.
