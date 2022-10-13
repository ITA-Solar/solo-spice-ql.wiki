- [Extension 0 - Results (Fit components and parameters)](#extension-0---results--fit-components-and-parameters-)
  * [Data cube](#data-cube)
  * [Keywords](#keywords)
  * [Keywords describing the whole ANA](#keywords-describing-the-whole-ana)
  * [Keywords describing each component](#keywords-describing-each-component)
  * [Keywords describing each parameter in a component](#keywords-describing-each-parameter-in-a-component)
  * [Study parameters valid for all Obs-HDUs in this file](#study-parameters-valid-for-all-obs-hdus-in-this-file)
  * [Other keywords valid for all Obs-HDUs in this file](#other-keywords-valid-for-all-obs-hdus-in-this-file)
  * [Keywords valid for this HDU (WINDOW0_77.05)](#keywords-valid-for-this-hdu--window0-7705-)
  * [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
  * [To be done](#to-be-done)
- [[[Extension 1 - Data|level3_fits_file_ext1]]](#--extension-1---data-level3-fits-file-ext1--)
- [[[Extension 2 - Lambda|level3_fits_file_ext2]]](#--extension-2---lambda-level3-fits-file-ext2--)
- [[[Extension 3 - Residuals|level3_fits_file_ext3]]](#--extension-3---residuals-level3-fits-file-ext3--)
- [[[Extension 4 - Weights|level3_fits_file_ext4]]](#--extension-4---weights-level3-fits-file-ext4--)
- [[[Extension 5 - Includes|level3_fits_file_ext5]]](#--extension-5---includes-level3-fits-file-ext5--)
- [[[Extension 6 - Constants|level3_fits_file_ext6]]](#--extension-6---constants-level3-fits-file-ext6--)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Extension 0 - Results (Fit components and parameters)


## Data cube

This extension contains the results of the fit, performed by CFIT_BLOCK. Each parameter for each fit component is given for each pixel, where the dimensions are as follows:

- Raster: Fit-parameters + Chi^2, X, Y
- Sit-and_stare: Fit-parameters + Chi^2, X, Y, Time (where NAXIS2 = 1)

Fit parameters include the Chi-squared parameter as the last parameter.


## Keywords

All keywords from the level 2 file are included in this extension's header. However, we describe here only the keywords that were added or edited in the process of creating the level 3 file. Click here to view a [[level 2 SPICE FITS file|level2_fits_file]].

    EXTNAME  = 'V01_50331981-000 ext01 results'                            /  Extension name              
    FILENAME = 'solo_L3_spice-n-sit_20210425T224556_V01_50331981-000.fits' /  Filename    
    L2EXTNAM = 'FLT02_Two Window_OB_ID_254_'                               /  Extension name in level 2 file         
    L2FILENA = 'solo_L2_spice-n-sit_20210425T224556_V01_50331981-000.fits' /  Level 2 filename    


## Keywords describing the whole ANA

    ANA_FILE = ANA filename  
    ANA_SRC  = Datasource of ANA  
    ANA_DEF  = Definition of ANA  
    ANA_MISS = Missing value in used data  
    ANA_LABL = Label of ANA  
    ANA_HIST = History of ANA  
    ANA_NCMP = Number of fit components, Min=1, Max=99

    RESEXT   = 'V01_50331981-000 ext01 results'                            /  Name of result extension  
    DATAEXT  = 'V01_50331981-000 ext01 data'                               /  Name of data input extension  
    LAMBDEXT = 'V01_50331981-000 ext01 lambda'                             /  Name of lambda extension  
    RESIDEXT = 'V01_50331981-000 ext01 residuals'                          /  Name of residual extension  
    WGTSEXT  = 'V01_50331981-000 ext01 weights'                            /  Name of weights extension  
    INCLEXT  = 'V01_50331981-000 ext01 include'                            /  Name of include extension  
    CONSTEXT = 'V01_50331981-000 ext01 constants'                          /  Name of const extension  

    NXDIM    = 1                                                           / No. of dims absorbed by analysis process

    XDIMTYnn = CTYPEnn of dimension nn absorbed by the fitting process
    XDIMEXnn = Name of extension containing the analysis process

    for SPICE:

    XDIMTY1  = 'WAVE'                                                      / Lambda dimension absorbed by fitting
    XDIMEX1  = 'V01_50331981-000 ext01 lambda'                             / Name of lambda extension  

                                                            
## Keywords describing each component

    CMPTYPnn = Type of Fit component nn ('Polynomial', 'Gauss', 'Broadened gauss', 'Voigt gauss', 'Chi-squared')  
    CMPNAMnn = Name of component nn  
    CMPSTRnn = Function string of component nn  
    CMPDESnn = Description of component nn  
    CMPMULnn = Indicates whether component nn is multiplicative  
    CMPINCnn = Indicates whether component nn is included in the fit  
    CMP_NPnn = Number of parameters for component nn ((n+1) for polynomials of order n, 3 for Gauss, 5 for broadened gauss, 4 for Voigt gauss, 1 for Chi-squared), Min 0, Max 27 ([ ,a,b...,z]).  


## Keywords describing each parameter in a component

    PNAMEnna = Name of parameter a (letter) for component nn  
    PDESCnna = Description of parameter a (letter) for component nn  
    PINITnna = Initial value of parameter a (letter) for component nn  
    PVALnna  = Value of parameter a (letter) for component nn  
    PMAXnna  = Maximum value of parameter a (letter) for component nn  
    PMINnna  = Minimum value of parameter a (letter) for component nn  
    PTRNAnna = Linear transformation coefficient A of parameter a (letter) for component nn in (e.g, Lambda = PRVALnna * PRTRAnna + PRTRBnna)  
    PTRNBnna = Linear transformation coefficient B of parameter a (letter) for component nn in (e.g, Lambda = PRVALnna * PRTRAnna + PRTRBnna)  
    PCONSnna = Indicates whether parameter a (letter) for component nn is constant  


## Study parameters valid for all Obs-HDUs in this file

    NWIN    =                    4 / Number of windows in level 3 file  
    L2NWIN  =                    4 / Total number of windows (incl. db and int win) in level 2 file  
                                                                                
                                                                                
## Other keywords valid for all Obs-HDUs in this file

    LEVEL   = 'L3      '           / Data processing level     
                                                                                
                                                                                
## Keywords valid for this HDU (WINDOW0_77.05)
                                                                                
    WINNO   = 2                    / Window number (starting at 0) within this study in this level 3 file
    L2WINNO = 2                    / Window number (starting at 0) within this study in level 2 file
    BTYPE   = ' '                  / Type of data                                   
    UCD     = ' '                  / Unified Content Descriptors v1.23           
    BUNIT   = ' '                  / Physical units of calibrated data              

                                                                 
## World Coordinate System (WCS) keywords

    CTYPE1  = 'PARAMETER'      /  Type of 1st coordinate (fit parameter)                        
    CNAME1  = 'Fit Parameter'          /  Name of 1st coordinate                        
    CUNIT1  = '        '           /  Units for 1st coordinate (for CRVAL1, CDELT1)  
    CRVAL1  =              1.00000 /  [] 1st coordinate of reference point          
    CDELT1  =              1.00000 /  [] Increment of 1st coord at ref point        
    CRPIX1  =              1.00000 /  [pixel] 1st pixel index of reference point    
    PC1_1   =              1.00000 /  Default value, no rotation                    
                                                                                
    CTYPE2  = 'HPLN-TAN'           /  Type of 2nd coordinate                        
    CNAME2  = 'Helioprojective longitude (Solar X) (Degenerate Dimension)' /  Name o  
    CUNIT2  = 'arcsec  '           /  Units for 2nd coordinate (for CRVAL2, CDELT2)  
    CRVAL2  =       -85.0371216134 /  [arcsec] 2nd coordinate of reference point    
    CDELT2  =        1.00000000000 /  [arcsec] Increment of 2nd coord at ref point  
    CRPIX2  =        1.00000000000 /  [pixel] 2nd pixel index of reference point    
    PC2_2   =       0.999394268335 /  Non-default value due to CROTA degrees S/C rol  
    PC2_3   =      0.0382112900591 /  Contribution of dim 3 to coord 2 due to roll  
                                                                                
    CTYPE3  = 'HPLT-TAN'           /  Type of 3rd coordinate                        
    CNAME3  = 'Helioprojective latitude (Solar Y), increases towards Solar North' /  
    CUNIT3  = 'arcsec  '           /  Units for 3rd coordinate (for CRVAL2, CDELT2)  
    CRVAL3  =       -64.5173355286 /  [arcsec] 3rd coordinate of reference point    
    CDELT3  =        1.09800000000 /  [arcsec] Increment of 3rd coord at ref point  
    CRPIX3  =        512.500000000 /  [pixel] 3rd pixel index of reference point    
    PC3_2   =     -0.0316947273392 /  Contribution of dim 2 to coord 3 due to roll  
    PC3_3   =       0.999394268335 /  Non-default value due to CROTA degrees S/C rol  
                                                                                
    CTYPE4  = 'UTC     '           / Type of 4th coordinate                         
    CNAME4  = 'Time    '           / Description of 4th coordinate                  
    CUNIT4  = 's       '           / Units for 4th coordinate (for CRVAL4, CDELT4)  
    CRVAL4  =       0.250000000000 / [s] 4th coord of ref point, relative to DATEREF  
    CDELT4  =        1.00000000000 / [s] Increment of 4th coord at ref point        
    CRPIX4  =              1.00000 / [pixel] 4th pixel index of reference point     
    PC4_4   =              1.00000 / Default value, no rotation                     
    PC4_2   =             10.00000 / Contribution of dim 2 to coord 4 due to roll  ; _optional, only for rasters_  


## To be done
- Level
- Version number of l2->l3 transformer
  - manually changed number in code?
  - dependent on spice_data, spice_create_l3_file, cfit_block, spice_ana2fitshdr


# [[Extension 1 - Data|level3_fits_file_ext1]]
# [[Extension 2 - Lambda|level3_fits_file_ext2]]
# [[Extension 3 - Residuals|level3_fits_file_ext3]]
# [[Extension 4 - Weights|level3_fits_file_ext4]]
# [[Extension 5 - Includes|level3_fits_file_ext5]]
# [[Extension 6 - Constants|level3_fits_file_ext6]]
