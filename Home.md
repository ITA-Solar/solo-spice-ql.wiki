# SPICE Quicklook and Data Analysis Software

- [Quicklook software](#quicklook-software)
- File management utilities
- [For Developers](#for-developers)

## Quicklook software

All quicklook software can be opened through one GUI:

`IDL> spice_xfiles`

This will open a window, which lets you search your local hard disk for spice files. (see [[here|spice_xfiles]] for details)


## For Developers
This repository includes a pre-commit git hook, that updates a specific line of each modified file with the current date and time. The line with this format will be edited:
```
; $Id: 2020-11-02 13:07 CET $
```
If the file you modified, does not contain this line yet, please add it, preferably append it to the procedure description at the beginning of the file. 

To make git aware of this hook, run this command after cloning the repository:
```
cd path_of_repository
git config --local core.hooksPath .githooks/
chmod +x .githooks/*
```
Git will then run the script _./githooks/pre-commit_ every time you commit something. This script will check each modified and staged file whether there is a line with the above format, and if yes, updates date and time and adds these changes to the commit.
