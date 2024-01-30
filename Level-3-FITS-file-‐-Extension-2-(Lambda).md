- [Level 3 FITS file - Extension 2 (Lambda)](#level-3-fits-file---extension-2--lambda-)
  * [[[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file---Extension-0-(Results)]]](#--extension-0---results--fit-components-and-parameters--level3-fits-file-ext0--)
  * [[[Extension 1 - Data|level3_fits_file_ext1]]](#--extension-1---data-level3-fits-file-ext1--)
  * [Extension 2 - Lambda](#extension-2---lambda)
    + [Data cube](#data-cube)
    + [Keywords](#keywords)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
  * [[[Extension 3 - Residuals|level3_fits_file_ext3]]](#--extension-3---residuals-level3-fits-file-ext3--)
  * [[[Extension 4 - Weights|level3_fits_file_ext4]]](#--extension-4---weights-level3-fits-file-ext4--)
  * [[[Extension 5 - Includes|level3_fits_file_ext5]]](#--extension-5---includes-level3-fits-file-ext5--)
  * [[[Extension 6 - Constants|level3_fits_file_ext6]]](#--extension-6---constants-level3-fits-file-ext6--)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# [[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file---Extension-0-(Results)]]
# [[Extension 1 - Data|level3_fits_file_ext1]]
# Extension 2 - Lambda


This extension is not saved by default, since it can easily be reproduced by using the function [[WCS_GET_COORD|WCS_GET_COORD]]
together with the WCS parameters from the data header. However, the user may decide to save this cube anyway, by setting the 
keyword SAVE_XDIM1 when calling [[ANA2FITS|ANA2FITS]].


## Data cube

This extension contains the wavelength for each pixel. The dimensions are as follows:

- Lambda, X, Y, Time


## General Keywords

    EXTNAME  = Extension name              
    RESEXT   = Extension name of results extension
    DATAEXT  = Extension name of data extension (this is a link to an external extension)
    XDIMXT1  = Extension name of 1st dimension absorbed by analysis
    WGTSEXT  = Extension name of weights extension
    INCLEXT  = Extension name of include extension
    CONSTEXT = Extension name of constant extension


## World Coordinate System (WCS) keywords
 
    WCSNAME = Name of coordinate system                                            
    LONPOLE = Native longitude of the celestial pole                                             
    SPECSYS = Spectral coord. not corrected for S/C velocity                                               
    VELOSYS = [m/s] Default for SPECSYS='TOPOCENT'                                               
 
    CTYPE1   = Type of 1st coordinate (fit parameter)                        
    CNAME1   = Name of 1st coordinate                        
    CUNIT1   = Units for 1st coordinate (for CRVAL1, CDELT1)  
    CRVAL1   = [] 1st coordinate of reference point          
    CDELT1   = [] Increment of 1st coord at ref point        
    CRPIX1   = [pixel] 1st pixel index of reference point    
    PC1_1    = Contribution of dim 1 to coord 1                    
                                                                                
    CTYPE2   = Type of 2nd coordinate                        
    CNAME2   = Name of 2nd coordinate  
    CUNIT2   = Units for 2nd coordinate (for CRVAL2, CDELT2)  
    CRVAL2   = [arcsec] 2nd coordinate of reference point    
    CDELT2   = [arcsec] Increment of 2nd coord at ref point  
    CRPIX2   = [pixel] 2nd pixel index of reference point    
    PC2_2    = Contribution of dim 2 to coord 2   
    PC2_3    = Contribution of dim 3 to coord 2  
                                                                                
    CTYPE3   = Type of 3rd coordinate                        
    CNAME3   = Name of 3rd coordinate  
    CUNIT3   = Units for 3rd coordinate (for CRVAL3, CDELT3)  
    CRVAL3   = [arcsec] 3rd coordinate of reference point    
    CDELT3   = [arcsec] Increment of 3rd coord at ref point  
    CRPIX3   = [pixel] 3rd pixel index of reference point    
    PC3_2    = Contribution of dim 2 to coord 3 due to roll  
    PC3_3    = Contribution of dim 3 to coord 3  
                                                                                
    CTYPE4   = Type of 4th coordinate                         
    CNAME4   = Description of 4th coordinate                  
    CUNIT4   = Units for 4th coordinate (for CRVAL4, CDELT4)  
    CRVAL4   = [s] 4th coord of ref point, relative to DATEREF  
    CDELT4   = [s] Increment of 4th coord at ref point        
    CRPIX4   = [pixel] 4th pixel index of reference point     
    PC4_2    = Contribution of dim 2 to coord 4 due to roll  ; _optional, only for rasters_  
    PC4_4    = Contribution of dim 4 to coord 4                    

    BTYPE    = Type of data                                   
    UCD      = Unified Content Descriptors v1.23           
    BUNIT    = Physical units of calibrated data              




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
                                                                                
EXTNAME = 'Lambda of ANA for OBS 50331869-001_00' /  Extension name             
RESEXT  = 'Results of ANA for OBS 50331869-001_00' /  Extension name of results  
DATAEXT = 'Data input to ANA for OBS 50331869-001_00' /  Extension name of data  
LAMBDEXT= 'Lambda of ANA for OBS 50331869-001_00' /  Extension name of lambda    
RESIDEXT= 'Residuals of ANA for OBS 50331869-001_00' /  Extension name of residuals  
WGTEXT  = 'Weights of ANA for OBS 50331869-001_00' /  Extension name of weights  
INCLEXT = 'Includes of ANA for OBS 50331869-001_00' /  Extension name of include  
CONSTEXT= 'Constants of ANA for OBS 50331869-001_00' /  Extension name of constants  
                                                                                                                                                                
                                                                 
### World Coordinate System (WCS) keywords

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
                                                                                
BTYPE   = 'WAVE    '           /  Type of data                                  
BUNIT   = 'nm      '           /  Physical units of data                        



## [[Extension 3 - Residuals|level3_fits_file_ext3]]
## [[Extension 4 - Weights|level3_fits_file_ext4]]
## [[Extension 5 - Includes|level3_fits_file_ext5]]
## [[Extension 6 - Constants|level3_fits_file_ext6]]
