# Level 3 FITS file

- [Level 3 FITS file](#level-3-fits-file)
  * [Extension 0 - Results (Fit components and parameters)](#extension-0---results--fit-components-and-parameters-)
    + [Data cube](#data-cube)
    + [Keywords](#keywords)
    + [Keywords describing the whole ANA](#keywords-describing-the-whole-ana)
    + [Keywords describing each component](#keywords-describing-each-component)
    + [Keywords describing each parameter in a component](#keywords-describing-each-parameter-in-a-component)
    + [Study parameters valid for all Obs-HDUs in this file](#study-parameters-valid-for-all-obs-hdus-in-this-file)
    + [Keywords valid for this HDU (WINDOW0_77.05)](#keywords-valid-for-this-hdu--window0-7705-)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
  * [[[Extension 1 - Data|level3_fits_file_ext1]]](#--extension-1---data-level3-fits-file-ext1--)
  * [[[Extension 2 - Lambda|level3_fits_file_ext2]]](#--extension-2---lambda-level3-fits-file-ext2--)
  * [[[Extension 3 - Residuals|level3_fits_file_ext3]]](#--extension-3---residuals-level3-fits-file-ext3--)
  * [[[Extension 4 - Weights|level3_fits_file_ext4]]](#--extension-4---weights-level3-fits-file-ext4--)
  * [[[Extension 5 - Includes|level3_fits_file_ext5]]](#--extension-5---includes-level3-fits-file-ext5--)
  * [[[Extension 6 - Constants|level3_fits_file_ext6]]](#--extension-6---constants-level3-fits-file-ext6--)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## [[Extension 0 - Results (Fit components and parameters)|level3_fits_file_ext0]]
## Extension 1 - Data


### Data cube

This extension contains the original data from the level 2 file, but rearranged so that XCFIT_BLOCK can read it. The dimensions are as following:

- Lambda , X , Y , Time


### Keywords

XTENSION= 'IMAGE   '           / IMAGE extension                                
BITPIX  =                  -32 / Number of bits per data pixel                  
NAXIS   =                    3 / Number of data axes                            
NAXIS1  =                   50 /                                                
NAXIS2  =                  160 /                                                
NAXIS3  =                  830 /                                                
PCOUNT  =                    0 / No Group Parameters                            
GCOUNT  =                    1 / One Data Group                                 
DATE    = '2021-12-21T11:12:49.000' /  Date and time of FITS file creation      
                                                                                
EXTNAME = 'Data input to ANA for OBS 50331869-001_00' /  Extension name         
RESEXT  = 'Results of ANA for OBS 50331869-001_00' /  Extension name of results 
DATAEXT = 'Data input to ANA for OBS 50331869-001_00' /  Extension name of data 
LAMBDEXT= 'Lambda of ANA for OBS 50331869-001_00' /  Extension name of lambda   
RESIDEXT= 'Residuals of ANA for OBS 50331869-001_00' /  Extension name of residu
WGTEXT  = 'Weights of ANA for OBS 50331869-001_00' /  Extension name of weights 
INCLEXT = 'Includes of ANA for OBS 50331869-001_00' /  Extension name of include
CONSTEXT= 'Constants of ANA for OBS 50331869-001_00' /  Extension name of consta
                                                                                
                                                                                
           ------------------------------------------                           
           | World Coordinate System (WCS) keywords |                           
           ------------------------------------------                           
CTYPE1  = 'WAVE    '           /  Type of 1st coordinate                        
CNAME1  = 'Wavelength'         /  Name of 1st coordinate                        
CUNIT1  = 'nm      '           /  Units for 1st coordinate (for CRVAL1, CDELT1) 
CRVAL1  =        77.0513370000 /  [nm] 1st coordinate of reference point        
CDELT1  =     0.00975170000000 /  [nm] Increment of 1st coord at ref point      
CRPIX1  =        25.5000000000 /  [pixel] 1st pixel index of reference point    
PC1_1   =        1.00000000000 /  Default value, no rotation                    
                                                                                
CTYPE2  = 'HPLN-TAN'           /  Type of 2nd coordinate                        
CNAME2  = 'Helioprojective longitude (Solar X), increases towards Solar West' / 
CUNIT2  = 'arcsec  '           /  Units for 2nd coordinate (for CRVAL2, CDELT2) 
CRVAL2  =       -81.5164043137 /  [arcsec] 2nd coordinate of reference point    
CDELT2  =                    4 /  [arcsec] Increment of 2nd coord at ref point  
CRPIX2  =        80.5000000000 /  [pixel] 2nd pixel index of reference point    
PC2_2   =       0.999714495423 /  Non-default value due to CROTA degrees S/C rol
PC2_3   =     0.00655892830316 /  Contribution of dim 3 to coord 2 due to roll  
                                                                                
CTYPE3  = 'HPLT-TAN'           /  Type of 3rd coordinate                        
CNAME3  = 'Helioprojective latitude (Solar Y), increases towards Solar North' / 
CUNIT3  = 'arcsec  '           /  Units for 3rd coordinate (for CRVAL3, CDELT3) 
CRVAL3  =       -65.8784495825 /  [arcsec] 3rd coordinate of reference point    
CDELT3  =        1.09800000000 /  [arcsec] Increment of 3rd coord at ref point  
CRPIX3  =        415.500000000 /  [pixel] 3rd pixel index of reference point    
PC3_2   =     -0.0870458731478 /  Contribution of dim 2 to coord 3 due to roll  
PC3_3   =       0.999714495423 /  Non-default value due to CROTA degrees S/C rol
                                                                                
CTYPE4  = 'UTC     '           /  Type of 4th coordinate                        
CNAME4  = 'Time (Degenerate Dimension)' /  Name of 4th coordinate               
CUNIT4  = 's       '           /  Units for 4th coordinate (for CRVAL4, CDELT4) 
CRVAL4  =        799.850000000 /  [s] 4th coordinate of reference point         
CDELT4  =        1.00000000000 /  [s] Increment of 4th coord at ref point       
CRPIX4  =        1.00000000000 /  [pixel] 4th pixel index of reference point    
PC4_4   =        1.00000000000 /  Default value, no rotation                    
PC4_2   =       -10.0000000000 /  Contribution of dim 2 to coord 4 due to roll  
                                                                                
BTYPE   = 'Intensity'          /   Type of data                                 
UCD     = 'phot.radiance;em.line' /   Unified Content Descriptors v1.23         
BUNIT   = 'W/m2/sr/nm'         /   Physical units of calibrated data            


                                                                 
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



## [[Extension 2 - Lambda|level3_fits_file_ext2]]
## [[Extension 3 - Residuals|level3_fits_file_ext3]]
## [[Extension 4 - Weights|level3_fits_file_ext4]]
## [[Extension 5 - Includes|level3_fits_file_ext5]]
## [[Extension 6 - Constants|level3_fits_file_ext6]]
