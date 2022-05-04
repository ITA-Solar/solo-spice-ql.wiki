# SPICE_DATA::get_bin_column_data
This method returns the content of one or more columns found in the binary extension table. If the given tag does not exist, the same structure is returned with empty strings.

## Syntax
`data = Obj->get_bin_column_data([tags])`

## Return Value
Array of structure of type:
`{wcsn:'', form:'', type:'', dim:'', unit:'', unit_desc:'', dmin:'', dmax:'', desc:'', values:ptr_new()}`

## Arguments
### tags
One or more column tags (e.g. 'MIRRPOS') as a scalar string or string array. If not provided, all columns will be returned.
