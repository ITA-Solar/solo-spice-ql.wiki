# FITS2ANA

FITS2ANA reads a FITS file and returns ana structure(s). The input FITS file must contain all the necessary extensions and keywords. [[ANA2FITS|ana2fits]] creates the correct FITS files. An ANA structure is used by e.g. XCFIT_BLOCK, it is created by e.g. MK_ANALYSIS.

If the FITS file is a SPICE level 3 file, the data will be rearranged, so that XCFIT_BLOCK can use it. Since the data block is stored as the original data block from level 2.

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
