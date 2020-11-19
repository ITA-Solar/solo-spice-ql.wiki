# SPICE_XFILES

SPICE_XFILES is a GUI to search for SPICE files on a local hard disk. When user selects a file [[SPICE_XCONTROL|spice_xcontrol]] is called with this file. SPICE_XCONTROL is a GUI that gives an overview of the content of the opened FITS file and lets the user access the different quicklook software.

### Syntax
`spice_xfiles`

### Arguments
None.

### Keywords
None.

### Description of the GUI
* `Exit`: Exits the program. This will also close all windows that have been opened by this instance of SPICE_XFILES, i.e. all instances of SPICE_XCONTROL, which in turn will close all windows that were opened by SPICE_XCONTROL.
* The top row also includes the SPICE logo as well as all logos of its ancestor.