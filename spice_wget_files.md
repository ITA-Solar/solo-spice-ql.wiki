# SPICE_WGET_FILES
This routine mirrors SPICE FITS files from Oslo.  Files are written to either a "level1" or "level2" subdirectory of the $SPICE_DATA directory.  Below each directory, the files are organized by date, e.g. "level2/2021/10/20".  Files no longer on the server are removed from the local copy.  The spice_catalog.txt files are also mirrored.

This routine is only for SPICE team members. The environment variable SPICE_PWD must be defined.

## Syntax
`spice_wget_files [, subpath] [, level=level]`

## Arguments
### subpath
Subdirectory path to mirror.  If not passed, the entire directory tree is mirrored.  Possible formats are:
* Day  : '2021/10/20'
* Month: '2021/10'
* Year : '2021'

## Keywords
### level
Data level, either 1 or 2.  Default=2.

## Environment Variables
### SPICE_DATA
Location of top of SPICE data tree.  Below this are the "level*" directories.
### SPICE_PWD
Password for the SPICE website.

## Restrictions
The environment variables SPICE_DATA and SPICE_PWD are required.