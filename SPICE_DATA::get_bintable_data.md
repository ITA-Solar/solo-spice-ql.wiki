Source code: [SPICE_DATA::get_bintable_data](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/objects/spice_data__define.pro#L2296)

Class: [[SPICE_DATA|SPICE_DATA]]

# Description
This method returns the content of one or more columns found in the binary extension table. If the given tag does not exist, the same structure is returned with empty fields, except the tag 'TTYPE' is populated with the provided ttype. When requesting the data of only one TTYPE, one can set the keyword VALUES_ONLY to receive the data only as an array, instead of the structure.

# Syntax
`data = spice_object->get_bintable_data( [ttypes] [, /values_only] )`

# Return Value
array of structure of type:  
`{wcsn:'', tform:'', ttype:'', tdim:'', tunit:'', tunit_desc:'', tdmin:'', tdmax:'', tdesc:'', extension:'', values:ptr_new()}`  
or the data only, i.e. an array of numbers.

# Arguments
## ttypes
One or more column TTYPES (e.g. 'MIRRPOS') as a scalar string or string array. If not provided, all columns will be returned.

# Keywords
## values_only
If set then only the values in the binary table extension is returned as an array, not the default output structure with metadata. This keyword is ignored if more than one TTYPE have been provided. If the desired TTYPE does not exist, a !NULL is returned.