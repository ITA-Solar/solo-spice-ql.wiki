- Nr of extension per window can vary, since some extensions are optional.

Result extension:

- Contains all ANA specific keywords, including FIT components and their parameters
- Does not contain level 2 keywords

Data extension:

- Contains original data
- Contains original header
- Possibly to be replaced by a link to level 2 data

Lambda extension:

- Optional
- By default: Not present at all. Will be recalculated from header of data extension, using fitshead2wcs and wcs_get_coord
- option to add the lambda cube 
- Or alternatively add the WCS parameters as a FITS header string array or structure, which will than be saved in header of lambda extension, with no data attached.

Weights, Include and Const extension:

- By default not present
- Will be added, if at least one value in the provided cube is not the default value
