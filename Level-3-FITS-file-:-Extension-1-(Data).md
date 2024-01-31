- [[[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file-:-Extension-0-(Results)]]](#--extension-0---results--fit-components-and-parameters--level-3-fits-file---extension-0--results---)
- [Extension 1 - Data](#extension-1---data)
  * [Data cube](#data-cube)
  * [Keywords](#keywords)
- [[[Extension 2 - Lambda|Level-3-FITS-file-:-Extension-2-(Lambda)]]](#--extension-2---lambda-level-3-fits-file---extension-2--lambda---)
- [[[Extension 3 - Weights|Level-3-FITS-file-:-Extension-3-(Weights)]]](#--extension-3---weights-level-3-fits-file---extension-3--weights---)
- [[[Extension 4 - Includes|Level-3-FITS-file-:-Extension-4-(Includes)]]](#--extension-4---includes-level-3-fits-file---extension-4--includes---)
- [[[Extension 5 - Constants|Level-3-FITS-file-:-Extension-5-(Constants)]]](#--extension-5---constants-level-3-fits-file---extension-5--constants---)
- [[[Extension X - Residuals|Level-3-FITS-file-:-Extension-X-(Residuals)]]](#--extension-x---residuals-level-3-fits-file---extension-x--residuals---)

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
# [[Extension 5 - Constants|Level-3-FITS-file-:-Extension-5-(Constants)]]
# [[Extension X - Residuals|Level-3-FITS-file-:-Extension-X-(Residuals)]]
