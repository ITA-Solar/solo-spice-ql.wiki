# Description
Routine to check user parameters to a procedure or function.

This routine checks whether a parameter fulfills some criteria. It checks the data type and the number of dimensions. Optionally, it can also check for minimum and/or maximum allowed values, or for object and structure names. If the parameter is undefined, then the DEFAULT value is returned if provided. If one of the tests fails a message is printed and a RETALL issued. These consequences can be suppressed by supplying the RESULT keyword.

# Syntax
`prits_tools.parcheck, parameter, parnum, name, types, valid_ndims [, default=default] [, maxval=maxval] [, minval=minval] [, valid_nelements=valid_nelements] [, /optional] [, structure_name=structure_name] [, object_name=object_name] [, disallow_subclasses] [, result=result]`

# Return value
This blabla returns a string or a number.

# Arguments
## arg1
Some required input.
## arg2
Some required input.

# Optional Input
## optArg1
Some optional input.
## optInput
Some optional input, as a keyword.

# Optional Output
## optOutput
Some optional output, as a keyword.

# Keywords
## keyword1
If set, then something weird happens
