# FITS2ANA

FITS2ANA reads a FITS file and returns ana structure(s). The input FITS file must contain all the necessary extensions and keywords. [[ANA2FITS|ana2fits]] creates the correct FITS files. An ANA structure is used by e.g. XCFIT_BLOCK, it is created by e.g. MK_ANALYSIS.

## Syntax
`anas = fits2ana(fitsfile [ ,titles=titles])`

## Return Value
Array of ANA structures, number of elements is the same as number of windows in the FITS file.

## Arguments
### fitsfile
Name and path to a FITS file (e.g. SPICE level 3 file)

## Keywords
### titles
Set this keyword to a named variable that receives the keyword EXTNAML2 for each window in a string array. The strings will be empty if this keyword does not exist.
