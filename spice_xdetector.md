# SPICE_XDETECTOR
SPICE_XDETECTOR is a GUI to view information about a SPICE FITS file and to access the different quicklook software with the SPICE file and selected windows.

## Syntax
`spice_xdetector, data, lindx [, group_leader=group_leader]`[, ncolors=ncolors]

## Arguments
### data
A SPICE_DATA object or a string containing the path to a SPICE FITS file.
### lindx
Line (windows) index array

## Keywords
### group_leader
The widget ID of the parent widget. If provided, the SPICE_XCONTROL will be closed when its parent is closed.
### ncolors
Number of colors for xdetector. Default is !d.n_colors<256.

## Description of the GUI
