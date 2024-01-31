- [Level 3 FITS file - Extension 1 (Data)](#level-3-fits-file---extension-1--data-)
  * [[[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file---Extension-0-(Results)]]](#--extension-0---results--fit-components-and-parameters--level3-fits-file-ext0--)
  * [Extension 1 - Data](#extension-1---data)
    + [Data cube](#data-cube)
    + [Keywords](#keywords)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
  * [[[Extension 2 - Lambda|level3_fits_file_ext2]]](#--extension-2---lambda-level3-fits-file-ext2--)
  * [[[Extension 3 - Residuals|level3_fits_file_ext3]]](#--extension-3---residuals-level3-fits-file-ext3--)
  * [[[Extension 4 - Weights|level3_fits_file_ext4]]](#--extension-4---weights-level3-fits-file-ext4--)
  * [[[Extension 5 - Includes|level3_fits_file_ext5]]](#--extension-5---includes-level3-fits-file-ext5--)
  * [[[Extension 6 - Constants|level3_fits_file_ext6]]](#--extension-6---constants-level3-fits-file-ext6--)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# [[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file-:-Extension-0-(Results)]]
# Extension 1 - Data


## Data cube

This extension contains the original header from the level 2 file. But it does not contain the data cube itself.
When reading the level 3 file using [[FITS2ANA|FITS2ANA]], the data cube is read from the level 2 file and rearranged so that
it can be used in [[XCFIT_BLOCK|XCFIT_BLOCK]]. The WAVE dimension must be the first dimension for XCFIT_BLOCK to work.

If the level 2 file cannot be found, then a warning is printed and a dummy data cube is created.


## Keywords

There are some adaptions and additions to the header of the original level 2 file:

     NAXIS    = Number of data axes                            
This is set to zero, since no data is saved in the extension. The keywords NAXISn are deleted. The original keywords
are added to the header with the following keywords:

    XDIMNA   = Number of data axes in the original data cube in level 2                            
    XDIMNA1  = Size of 1st dimension in the original data cube in level 2  
    XDIMNA2  = Size of 2nd dimension in the original data cube in level 2  
    XDIMNA3  = Size of 3rd dimension in the original data cube in level 2  
    XDIMNA4  = Size of 4th dimension in the original data cube in level 2  


The keywords pointing to the other extensions of this data window are also added to the header:

    RESEXT   = Extension name of results extension
    DATAEXT  = Extension name of data extension (this is a link to an external extension)
    XDIMXT1  = Extension name of 1st dimension absorbed by analysis
    WGTSEXT  = Extension name of weights extension
    INCLEXT  = Extension name of include extension
    CONSTEXT = Extension name of constant extension


# [[Extension 2 - Lambda|Level-3-FITS-file-:-Extension-2-(Lambda)]]
# [[Extension 3 - Weights|Level-3-FITS-file-:-Extension-3-(Weights)]]
# [[Extension 4 - Includes|Level-3-FITS-file-:-Extension-4-(Includes)]]
# [[Extension 5 - Constants|Level-3-FITS-file-:-Extension-5-(Constants)]]## [[Extension X - Residuals|Level-3-FITS-file-:-Extension-X-(Residuals)]]
