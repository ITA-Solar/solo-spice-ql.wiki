# Description
This routine searches the SPICE catalog to find observations where the specified pointing falls within the SPICE field-of-view at the specified date/time or range.

# Syntax
`Result = SPICE_FIND_OBSERVATIONS( Date, SolarX, SolarY [, count=count] [, catfile=catfile] [, /carrington] [, /stonyhurst] [, /earth] [, dateref=dateref] [, margin=margin] [, errmsg=errmsg] )`

# Return value
The result of the function is a list of filenames matching the search criteria.  If no matches are found, the null string is passed.

# Arguments
## Date
Date/time to search.  Can be a single value, or a range of values.  Note that if only the date is passed, the time is assumed to be '00:00:00'.  See the example above for how this affects searching over a range of dates.
## SolarX. SolarY
Location in arcseconds of the feature to be searched for.

# Optional Input
## catfile
Name of the catalog file to read in.  Defaults to $SPICE_DATA/spice_catalog.csv.
## margin
Margin in arcseconds to apply to the SPICE raster values.  Default is no margin.

# Optional Output
## count
Returns the number of matching files found.

# Keywords
## carrington
If set, then the pointing parameters to check are Carrington longitudes and latitudes instead of arcseconds.
## stonyhurst
If set, then the pointing parameters to check are heliographic longitude (relative to the central meridian) and latitude.  Overrides /CARRINGTON.
## earth
If set, then the pointing parameters to check are arcseconds as seen from Earth.  (Uses Carrington option.)  Overrides /STONYHURST or /CARRINGTON.

Note that the /CARRINGTON, /STONYHURST, or /EARTH options can be slow when searching over large time periods.