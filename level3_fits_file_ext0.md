# Level 3 FITS file

- [Level 3 FITS file](#level-3-fits-file)
  * [Extension 0 - Results (Fit components and parameters)](#extension-0---fit-components-and-parameters--result-)
    + [Keywords](#keywords)
    + [Keywords describing the whole ANA](#keywords-describing-the-whole-ana-)
    + [Keywords describing each component](#keywords-describing-each-component)
    + [Keywords describing each parameter in a component](#keywords-describing-each-parameter-in-a-component)
    + [Study parameters valid for all Obs-HDUs in this file](#study-parameters-valid-for-all-obs-hdus-in-this-file)
    + [Other keywords valid for all Obs-HDUs in this file](#other-keywords-valid-for-all-obs-hdus-in-this-file)
    + [STUDYFLG and its derived keywords](#studyflg-and-its-derived-keywords)
    + [Keywords valid for this HDU (WINDOW0_77.05)](#keywords-valid-for-this-hdu--window0-7705-)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
    + [Auxiliary data and reference to bintab with variable keywords](#auxiliary-data-and-reference-to-bintab-with-variable-keywords)
    + [Keywords describing processing steps](#keywords-describing-processing-steps)
    + [Hardware and software processing environment](#hardware-and-software-processing-environment)
    + [SOLARNET keywords, and additional keywords](#solarnet-keywords--and-additional-keywords)
    + [Solar Ephemeris Keywords](#solar-ephemeris-keywords)
    + [Keywords describing window placement on destretched detector](#keywords-describing-window-placement-on-destretched-detector)
    + [HISTORY and checksums](#history-and-checksums)
  * [[[Extension 1 - Data|level3_fits_file_ext1]]](#--extension-1---data-level3-fits-file-ext1--)
  * [[[Extension 2 - Lambda|level3_fits_file_ext2]]](#--extension-2---lambda-level3-fits-file-ext2--)
  * [[[Extension 3 - Residuals|level3_fits_file_ext3]]](#--extension-3---residuals-level3-fits-file-ext3--)
  * [[[Extension 4 - Weights|level3_fits_file_ext4]]](#--extension-4---weights-level3-fits-file-ext4--)
  * [[[Extension 5 - Includes|level3_fits_file_ext5]]](#--extension-5---includes-level3-fits-file-ext5--)
  * [[[Extension 6 - Constants|level3_fits_file_ext6]]](#--extension-6---constants-level3-fits-file-ext6--)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Extension 0 - Results (Fit components and parameters)


### Data cube

This extension contains the results of the fit, performed by CFIT_BLOCK. Each parameter for each fit component is given for each pixel, where the dimensions are as following:

- Raster: Fit-parameters + Chi^2, X, Y
- Sit-and_stare: Fit-parameters + Chi^2, X, Y, Time (where NAXIS2 = 1)

Fit parameters include Chi-squared parameter as last parameter.


### Keywords

In this extension's header all keywords from the level 2 file are also included. However, we describe here only the keywords that were added or edited in the process of creating the level 3 file.

EXTNAME = 'Results of ANA for OBS 50331981-000_01' /  Extension name            
FILENAME= 'solo_L3_spice-n-sit_20210425T224556_V01_50331981-000.fits' /  Filename  
EXTNAML2= 'FLT02_Two Window_OB_ID_254_' /  Extension name in level 2 file       
FILENAL2= 'solo_L2_spice-n-sit_20210425T224556_V01_50331981-000.fits' /  Level 2 filename  


### Keywords describing the whole ANA

ANAFILE = ANA filename  
ANADSRC = Datasource of ANA  
ANADEF = Definition of ANA  
ANAMISS = Missing value in used data  
ANALABEL = Label of ANA  
ANAHISTO = History of ANA  
COMPCNT = Number of fit components

All datacubes belonging to the ANA:
- Result (fit parameters + Chi^2 , X , Y , time) (in this extension)
- Fit (struct, number of fit components) (as keywords in this extension)
- Data (lambda , X , Y , time)
- Lambda (lambda , X , Y , time)
- Residual (lambda , X , Y , time)
- Weights (lambda , X , Y , time)
- Include (fit components , X , Y , time)
- Const (fit parameters , X , Y , time)

RESEXT   = Name of result extension
DATAEXT  = Name of data input extension
LAMBDEXT = Name of lambda extension
RESIDEXT = Name of residual extension  
WGTEXT   = Name of weights extension  
INCLEXT  = Name of include extension  
CONSTEXT = Name of const extension  

                                                            
### Keywords describing each component

CMPTYPnn = Type of Fit component nn ('Polynomial', 'Gauss', 'Broadened gauss', 'Voigt gauss', 'Chi-squared')  
CMPNAMnn = Name of component nn  
CMPSTRnn = Function string of component nn  
CMPDESnn = Description of component nn  
CMPMULnn = Indicates whether component nn is multiplicative  
CMPINCnn = Indicates whether component nn is included in fit  
PARCNTnn = Number of parameters for component nn ((n+1) for polynomials of order n, 3 for Gauss, 5 for broadened gauss, 4 for Voigt gauss, 1 for Chi-squared)  


### Keywords describing each parameter in a component

PRNAMnna = Name of parameter a (letter) for component nn  
PRDESnna = Description of parameter a (letter) for component nn  
PRINInna = Initial value of parameter a (letter) for component nn  
PRVALnna = Value of parameter a (letter) for component nn  
PRMAXnna = Maximum value of parameter a (letter) for component nn  
PRMINnna = Minimum value of parameter a (letter) for component nn  
PRTRAnna = Linear coefficient of parameter a (letter) for component nn in (Lambda = PRVAL * PRTRA + PRTRB)  
PRTRBnna = Linear offset of parameter a (letter) for component nn in (Lambda = PRVAL * PRTRA + PRTRB)  
PRCONnna = Indicates whether parameter a (letter) for component nn is constant  


### Study parameters valid for all Obs-HDUs in this file

NWIN    =                    4 / Number of windows in level 3 file  
NWIN_L2 =                    4 / Total number of windows (incl. db and int win)  
                                                                                
                                                                                
### Keywords valid for this HDU (WINDOW0_77.05)
                                                                                
**BTYPE   = ' '          / Type of data**                                   
**UCD     = ' ' / Unified Content Descriptors v1.23**           
**BUNIT   = ' '         / Physical units of calibrated data**              

                                                                 
### World Coordinate System (WCS) keywords

CTYPE1  = 'FIT PARAMETER'      /  Type of 1st coordinate                        
CNAME1  = 'Parameter'          /  Name of 1st coordinate                        
CUNIT1  = '        '           /  Units for 1st coordinate (for CRVAL1, CDELT1)  
CRVAL1  =              1.00000 /  [] 1st coordinate of reference point          
CDELT1  =              0.00000 /  [] Increment of 1st coord at ref point        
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



## [[Extension 1 - Data|level3_fits_file_ext1]]
## [[Extension 2 - Lambda|level3_fits_file_ext2]]
## [[Extension 3 - Residuals|level3_fits_file_ext3]]
## [[Extension 4 - Weights|level3_fits_file_ext4]]
## [[Extension 5 - Includes|level3_fits_file_ext5]]
## [[Extension 6 - Constants|level3_fits_file_ext6]]
