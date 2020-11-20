# SPICE_XCONTROL
SPICE_XCONTROL is a GUI to view information about a SPICE FITS file and to access the different quicklook software with the SPICE file and selected windows.

## Syntax
`spice_xcontrol, data [, group_leader=group_leader]`

## Arguments
#### data
A SPICE_DATA object or a string containing the path to a SPICE FITS file.

## Keywords
### group_leader
The widget ID of the parent widget. If provided, the SPICE_XCONTROL will be closed when its parent is closed.

## Description of the GUI
### Left column
This column contains all the buttons.