- [[Level 3 FITS file|Level-3-FITS-file]]
- [[[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file-:-Extension-0-(Results)]]](#--extension-0---results--fit-components-and-parameters--level-3-fits-file---extension-0--results---)
- [[[Extension 1 - Data|Level-3-FITS-file-:-Extension-1-(Data)]]](#--extension-1---data-level-3-fits-file---extension-1--data---)
- [[[Extension X - Lambda|Level-3-FITS-file-:-Extension-X-(Lambda)]]](#--extension-x---lambda-level-3-fits-file---extension-x--lambda---)
- [[[Extension 2 - Weights|Level-3-FITS-file-:-Extension-2-(Weights)]]](#--extension-2---weights-level-3-fits-file---extension-2--weights---)
- [[[Extension 3 - Includes|Level-3-FITS-file-:-Extension-3-(Includes)]]](#--extension-3---includes-level-3-fits-file---extension-3--includes---)
- [[[Extension 4 - Constants|Level-3-FITS-file-:-Extension-4-(Constants)]]](#--extension-4---constants-level-3-fits-file---extension-4--constants---)
- [Extension 5 - Residuals](#extension-5---residuals)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Extension 5 - Residuals


This extension is not saved in the FITS file, since it can be reproduced using the fit parameters and the original
data cube from the level 2 file.



    RESEXT   = Extension name of the results extension
    DATAEXT  = Extension name of the data extension (this is a link to an external extension, if data cube is not saved in this file)
    WGTSEXT  = Extension name of the weights extension
    INCLEXT  = Extension name of the include extension
    CONSTEXT = Extension name of the constant extension
    RESIDEXT = Extension name of the residuals extension
