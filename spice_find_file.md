# SPICE_FIND_FILE
This routine returns the name (or names) of SPICE raster files that correspond to the specified time. The logic for what filename(s) is returned is as follows.

If time lies between two files of the same sequence, the older one is returned. Otherwise, the file that is nearest time is returned.

The routine only checks the specified day and the previous day for the existence of files.

## Syntax
`Result = SPICE_FIND_FILE(time_start [, time_end=time_end] [, level=level] [, top_dir=top_dir] [, path_index=path_index] [, count_file=count_file] [, count_seq=count_seq] [, /SEQUENCE] [, /ALL] [, /NO_LEVEL] [, /NO_TREE_STRUCT] [, /SEARCH_SUBDIR] [, /QUIET ] )`

## Return Value
A string or string array containing the full path to a SPICE file or files. If there are no matches, then an empty string is returned. If the keyword SEQUENCE is set, then a LIST is returned.

## Arguments
### time_start
This can be in any format accepted by the ANYTIM suite of routines. For example, '1-jan-2010', '2010-01-01 05:00'. This is either the time for which the file closest to it is returned, or the start of the time window to be searched, in case 'time_end' is also provided.

## Keywords
### time_end
This can be in any format accepted by the ANYTIM suite of routines. For example, '1-jan-2010', '2010-01-01 05:00'. This is the end of the time window to be searched.
### level
Desired level of the data (0, 1 or 2 (default)).
