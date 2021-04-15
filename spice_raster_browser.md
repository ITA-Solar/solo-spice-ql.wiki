# SPICE_RASTER_BROWSER
SPICE_RASTER_BROWSER is a GUI used to browse 3D SPICE data cubes. It has been adapted from the EIS_RASTER_BROWSER routine available in the Hinode/EIS Solarsoft distribution.

## Syntax
`spice_raster_browser, data [, chunk_size=chunk_size] [, no_goes=no_goes] [, retina=retina] [, quiet=quiet]`

## Arguments
### data
A SPICE_DATA object or a string containing the path to a SPICE FITS file.

## Keywords
### chunk_size
Only applicable for sit-and-stare data. It defines the size of the chunks (in number of exposures) to be displayed.
### no_goes
This disables the GOES plot.
### retina
If set, the the fonts will be smaller.
### quiet
If set, then do not print messages to the IDL command window.


## Description of the GUI
