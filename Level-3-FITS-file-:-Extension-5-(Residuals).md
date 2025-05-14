- [[Level 3 FITS file|Level-3-FITS-file]]
- [[[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file-:-Extension-0-(Results)]]](#--extension-0---results--fit-components-and-parameters--level-3-fits-file---extension-0--results---)
- [[[Extension 1 - Data|Level-3-FITS-file-:-Extension-1-(Data)]]](#--extension-1---data-level-3-fits-file---extension-1--data---)
- [[[Extension 2 - Lambda|Level-3-FITS-file-:-Extension-2-(Lambda)]]](#--extension-2---lambda-level-3-fits-file---extension-2--lambda---)
- [[[Extension 3 - Weights|Level-3-FITS-file-:-Extension-3-(Weights)]]](#--extension-3---weights-level-3-fits-file---extension-3--weights---)
- [[[Extension 4 - Includes|Level-3-FITS-file-:-Extension-4-(Includes)]]](#--extension-4---includes-level-3-fits-file---extension-4--includes---)
- [[[Extension 5 - Constants|Level-3-FITS-file-:-Extension-5-(Constants)]]](#--extension-5---constants-level-3-fits-file---extension-5--constants---)
- [Extension X - Residuals](#extension-x---residuals)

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
