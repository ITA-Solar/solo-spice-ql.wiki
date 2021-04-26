# SPICE_DATA::get_window_data
This method returns the data of the specified window. If 'load' keyword is set, the function returns a copy of the array, otherwise a link to the array in the file.

## Syntax
`data = Obj->get_window_data(window_index [, /load] [, /nodescale])`

## Return Value
Returns either a link to the data, or the array itself.

## Arguments
### window_index
The index of the desired window.

## Keywords
### load
If set, the data is read from the file and returned as an array.
### nodescale
If set, does not call descale_array, ignored if 'load' is not set.
