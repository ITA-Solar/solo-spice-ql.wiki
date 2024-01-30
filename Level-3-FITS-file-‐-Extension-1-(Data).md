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


# [[Extension 0 - Results (Fit components and parameters)|Level-3-FITS-file---Extension-0-(Results)]]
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

XTENSION= 'IMAGE   '           / IMAGE extension                                
BITPIX  =                  -32 / Number of bits per data pixel                  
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
                                                                                
BTYPE   = 'Intensity'          /   Type of data                                 
UCD     = 'phot.radiance;em.line' /   Unified Content Descriptors v1.23         
BUNIT   = 'W/m2/sr/nm'         /   Physical units of calibrated data            



# [[Extension 2 - Lambda|level3_fits_file_ext2]]
# [[Extension 3 - Residuals|level3_fits_file_ext3]]
# [[Extension 4 - Weights|level3_fits_file_ext4]]
# [[Extension 5 - Includes|level3_fits_file_ext5]]
# [[Extension 6 - Constants|level3_fits_file_ext6]]
