# Level 3 FITS file

- [Level 3 FITS file](#level-3-fits-file)
  * [[[Extension 0 - Data|level3_fits_file]]](#--extension-0---data-level3-fits-file--)
  * [Extension 1 - Result](#extension-1---result)
    + [Keywords](#keywords)
    + [Keywords valid for this HDU](#keywords-valid-for-this-hdu)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system-wcs-keywords)
  * [[[Extension 2 - xxx|level3_fits_file_ext2]]](#--extension-2---xxx-level3-fits-file-ext2--)
  * [[[Extension 3 - xxx|level3_fits_file_ext3]]](#--extension-3---xxx-level3-fits-file-ext3--)


## [[Extension 0 - Data|level3_fits_file]]

## Extension 0 - Fit components and parameters

All fit parameters of all fit components combined, plus Chi-squared.

- Raster: Fit-parameter, X, Y
- Sit-and_stare: Fit-parameter, X, Y, Time ??? (to be checked), NAXIS2 = 1

### Keywords

SIMPLE  =                    T / Written by IDL:  Tue Jun  1 19:05:08 2021      
BITPIX  =                  -32 / Real*4 (floating point)                        
NAXIS   =                    4 / Number of dimensions                           ; _possibly 3_  
NAXIS1  =                    5 / Number of fit parameters  
NAXIS2  =                  160 / Number of slit positions (x)                   
NAXIS3  =                  830 / Number of pixels along slit (y)                
NAXIS4  =                    1 / Number of exposures per slit position (time)   ;  _optional_  
DATE    = '2021-09-21T19:05:08' / Date and time of FITS file creation           ; _Date of creation of Level 3 file_  
EXTEND  =                    T /  FITS dataset may contain extensions           
EXTNAME = 'Fit parameters for ' + EXTNAME from L2 file / Extension name                          


### Keywords valid for this HDU
                                                                                
FILENAL2 = 'solo_L2_spice-n-ras_20210322T112721_V05_50331869-001.fits' / Level 2 filename      
EXTNAML2 = '[Ref.] Ne VIII 770 - Peak' / Extension name in level 2 file                         
**BTYPE   = ' '          / Type of data**                                   
**BUNIT   = ' '         / Physical units of calibrated data**              
NTOTPIX =              3698880 / Number of potentially usable pixels excl padded
NSATPIX =                    0 / Number of fully saturated pixels in L1 file    
NDATAPIX=              3698880 / Number of usable pixels excl padded/NaN/NSATPIX
                                                                                
PCT_DATA=              100.000 / NDATAPIX/NTOTPIX*100                           
PCT_LOST=              0.00000 / NLOSTPIX/NTOTPIX*100                           
PCT_SATP=              0.00000 / NSATPIX/ NTOTPIX*100                           
                                                                                
RESIDEXT = Name of residual extension  
WGTEXT   = Name of weights extension  
INCLEXT  = Name of include extension  
CONSTEXT = Name of const extension  

                                                            
### Keywords describing each component

All elements of component in ANA:
- Name (string)
- Func_name ('comp_poly', 'comp_gauss', 'comp_bgauss', 'comp_voig')
- Func_string ('p0', 'g', 'b', 'v')
- Multiplicative (0, 1)
- Include (0, 1)
- Description (string array)
- Param (struct array)

CMPTYPnn = Type of Fit component nn ('Gauss', 'Polynomial', 'Broadened gauss', 'Voigt gauss', 'Chi-squared')  
CMPNAMnn = Name of component nn  
CMPMULnn = Indicates whether component nn is multiplicative  
CMPINCnn = Indicates whether component nn is included in fit  
CMPCNTnn = Number of parameters for component nn (3 for Gauss, (n+1) for polynomials of order n, 5 for broadened gauss, 4 for Voigt gauss, 1 for Chi-squared)  


### Keywords describing each parameter in a component

All elements of parameters in a component in ANA:
- Name ('c0', 'Amplitude', 'Position', 'Width', 'B_Amp', 'Asym', 'Rwidth' or user-defined)  
- Description (string array)  
- Initial
- Value
- Const (0, 1)
- Max_val
- Min_val
- Trans_a
- Trans_b

PRNAMnna = Name of parameter a (letter) for component nn  
PRINInna = Initial value of parameter a (letter) for component nn  
PRVALnna = Value of parameter a (letter) for component nn  
PRMAXnna = Maximum value of parameter a (letter) for component nn  
PRMINnna = Minimum value of parameter a (letter) for component nn  
PRTRAnna = Linear coefficient of parameter a (letter) for component nn (Lambda = PRVAL * PRTRA + PRTRB)  
PRTRBnna = Linear coefficient of parameter a (letter) for component nn (Lambda = PRVAL * PRTRA + PRTRB)  
PRCONnna = Indicates whether parameter a (letter) for component nn is constant  


### World Coordinate System (WCS) keywords

WCSNAME = 'Helioprojective-cartesian' / Name of coordinate system               
LONPOLE =              180.000 / [deg] Native longitude of celestial pole       
SPECSYS = 'TOPOCENT'           / Spectral coord. not corrected for S/C velocity 
VELOSYS =              0.00000 / [m/s] Default for SPECSYS='TOPOCENT'           
                                                                                
CTYPE1  = 'FIT PARAMETER'           / Type of 1st coordinate                         
CNAME1  = 'Parameter'         / Description of 1st coordinate                  
CUNIT1  = '        '           / Units for 1st coordinate (for CRVAL1, CDELT1)  
CRVAL1  =        1 / [] 1st coordinate of reference point         
CDELT1  =     1 / [] Increment of 1st coord at ref point       
CRPIX1  =              1.0000 / [pixel] 1st pixel index of reference point     
PC1_1   =              1.00000 / Default value, no rotation                     
                                                                             
CTYPE2  = 'HPLN-TAN'           / Type of 2nd coordinate                         
CNAME2  = 'Helioprojective longitude (Solar X), increases towards Solar West' / 
CUNIT2  = 'arcsec  '           / Units for 2nd coordinate (for CRVAL2, CDELT2)  
CRVAL2  =       -81.5164043137 / [arcsec] 2nd coordinate of reference point     
CDELT2  =                    4 / [arcsec] Increment of 2nd coord at ref point   
CRPIX2  =              80.5000 / [pixel] 2nd pixel index of reference point     
**PC2_2   =       0.999714495423 / Non-default value due to CROTA degrees S/C roll**
**PC2_3   =     0.00655892830316 / Contribution of dim 3 to coord 2 due to roll**   
                                                                                
CTYPE3  = 'HPLT-TAN'           / Type of 3rd coordinate                         
CNAME3  = 'Helioprojective latitude (Solar Y), increases towards Solar North' / 
CUNIT3  = 'arcsec  '           / Units for 3rd coordinate (for CRVAL3, CDELT3)  
CRVAL3  =       -65.8784495825 / [arcsec] 3rd coordinate of reference point     
CDELT3  =        1.09800000000 / [arcsec] Increment of 3rd coord at ref point   
CRPIX3  =              415.500 / [pixel] 3rd pixel index of reference point     
**PC3_2   =     -0.0870458731478 / Contribution of dim 2 to coord 3 due to roll**   
**PC3_3   =       0.999714495423 / Non-default value due to CROTA degrees S/C roll**
                                                                                
CTYPE4  = 'UTC     '           / Type of 4th coordinate                         
CNAME4  = 'Time (Degenerate Dimension)' / Description of 4th coordinate         
CUNIT4  = 's       '           / Units for 4th coordinate (for CRVAL4, CDELT4)  
CRVAL4  =        799.850000000 / [s] 4th coord of ref point, relative to DATEREF
CDELT4  =        1.00000000000 / [UTC] Degenerate dimension; default value      
CRPIX4  =              1.00000 / [pixel] 4th pixel index of reference point     
PC4_4   =              1.00000 / Default value, no rotation                     
**PC4_2   =       -10.0000000000 / Contribution of dimension 2 to coordinate 4**    


## [[Extension 2 - xxx|level3_fits_file_ext2]]
## [[Extension 3 - xxx|level3_fits_file_ext3]]
