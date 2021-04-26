# SPICE_DATA::get_window_data
This method returns the data of the specified window. If 'load' keyword is set, the function returns a copy of the array, otherwise a link to the array in the file.

## Syntax
`data = Obj->get_window_data(window_index [, /load] [, /nodescale])`

## Return Value
Returns the data of the specified window. If 'load' keyword is set, the function returns a copy of the array, otherwise a link to the array in the file.

## Arguments
### window_index
A path to a SPICE FITS file.
