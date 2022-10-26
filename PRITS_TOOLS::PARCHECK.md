# Description
Routine to check user parameters to a procedure or function.

This routine checks whether a parameter fulfills some criteria. It checks the data type and the number of dimensions. Optionally, it can also check for minimum and/or maximum allowed values, or for object and structure names. If the parameter is undefined, then the DEFAULT value is returned if provided. If one of the tests fails a message is printed and a RETALL issued. These consequences can be suppressed by supplying the RESULT keyword.

# Syntax
`prits_tools.parcheck, parameter, parnum, name, types, valid_ndims [, default=default] [, maxval=maxval] [, minval=minval] [, valid_nelements=valid_nelements] [, /optional] [, structure_name=structure_name] [, object_name=object_name] [, disallow_subclasses] [, result=result]`

# Arguments
## PARAMETER
Parameter passed to the routine.
## PARNUM
Integer parameter number. This information will be used in a possible error message. If set to zero the parameter is assumed to be a keyword.
## NAME
The name of the parameter. This information will be used in a possible error message.
## TYPES
Integer or string, scalar or vector of valid types:
  - 0 = `undefined`
  - 1 = `byte` ;       2 = `int` ;     3 = `long`
  - 4 = `float` ;      5 = `double` ;  6 = `complex`
  - 7 = `string` ;     8 = `struct` ;  9 = `complex`
  - 12 = `uint` ;      13 = `ulong` ;  14 = `long64`
  - 15 = `ulong64`
  - 10 = `pointer`
  - 11 = `objref` (any object, including 'list', 'hash', 'dictionary' and 'orderedhash')

Additional valid string types, which signify a collection of valid types: (in paranthesis are the valid type numbers that are included)

  - `unsigned` (1, 12, 13, 15)
  - `signed` (2, 3, 14)
  - `integers` (unsigned + signed = 1, 2, 3, 12, 13, 14, 15)
  - `floats` (4, 5)
  - `numeric` (integers + floats = 1, 2, 3, 4, 5, 12, 13, 14, 15)
  - `multiplicative` (numeric + 6, 9 = 1, 2, 3, 4, 5, 6, 9, 12, 13, 14, 15)

Even more valid string types:
  - `time` (checks if input has a valid time format, calls 'valid_time')
  - `time0` (same as 'time' but zero is a valid time)

## VALID_NDIMS
Integer, scalar or vector, giving number of allowed dimensions. For scalar values, the number of dimensions is zero.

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
