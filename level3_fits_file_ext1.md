# Level 3 FITS file

- [Level 3 FITS file](#level-3-fits-file)
  * [[[Extension 0 - Data|level3_fits_file]]](#--extension-0---data-level3-fits-file--)
  * [Extension 1 - Result](#extension-1---result)
    + [Keywords](#keywords)
    + [Keywords valid for this HDU (WINDOW0_77.05)](#keywords-valid-for-this-hdu--window0-7705-)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
  * [[[Extension 2 - xxx|level3_fits_file_ext2]]](#--extension-2---xxx-level3-fits-file-ext2--)
  * [[[Extension 3 - xxx|level3_fits_file_ext3]]](#--extension-3---xxx-level3-fits-file-ext3--)


## [[Extension 0 - Data|level3_fits_file]]

## Extension 1 - Result

- Raster: Fit-parameter, X, Y
- Sit-and_stare: Fit-parameter, X, Y, Time ??? (to be checked), NAXIS2 = 1

### Keywords

SIMPLE  =                    T / Written by IDL:  Tue Jun  1 19:05:08 2021      
BITPIX  =                  -32 / Real*4 (floating point)                        
NAXIS   =                    4 / Number of dimensions                           ; _possibly 3_  
**NAXIS1  =                   50 / Number of fit parameters**  
**NAXIS2  =                  160 / Number of slit positions (x)**                   
**NAXIS3  =                  830 / Number of pixels along slit (y)**                
NAXIS4  =                    1 / Number of exposures per slit position (time)   ;  _optional_  
EXTEND  =                    T /  FITS dataset may contain extensions           
DATE    = '2021-09-21T19:05:08' / Date and time of FITS file creation           ; _Date of creation of Level 3 file_  
                                                                                
**EXTNAME = 'Result'** / Extension name                          
**FILENAME= 'solo_L3_spice-n-ras_20210322T112721_V05_50331869-001.fits'** / FI   

### Keywords valid for this HDU (WINDOW0_77.05)

WIN_TYPE= 'Narrow-slit Spectral' / Description of window type                   
DATAPROD= 'Narrow-slit Spectral Raster' / WIN_TYPE+STUDYTYP                     
TELESCOP= 'SOLO/SPICE/SW'      / Telescope/Sensor name/Detector array name      
DETECTOR= 'SW      '           / Detector array name                            
WINNO   =                    0 / Window number (starting at 0) within this study
WINTABID=                  136 / Index in on-board window data table (0-255)    
MISOWIN =                 2927 / Ground window ID used in MISO planning tool    
WINSHIFT=                   -1 / [pixel] Win redshift rel to win 2927 base pos. 
SLIT_ID =                    2 / Slit ID (0-3)                                  
SLIT_WID=                    4 / [arcsec] Slit width                            
DUMBBELL=                    0 / 0/1/2: not a dumbbell/lower dumbbel/upper dumbb
                                                                                
WAVEUNIT=                   -9 / Power of 10 by which the metre is multiplied   
WAVEMIN =        76.8075445000 / [nm] Left edge of first read detector pixel    
WAVEMAX =        77.2951295000 / [nm] Right edge of last read detector pixel    
WINWIDTH=       0.487585000000 / [nm] Window width                              
                                                                                
BTYPE   = 'Intensity'          / Type of data                                   
UCD     = 'phot.radiance;em.line' / Unified Content Descriptors v1.23           
BUNIT   = 'W/m2/sr/nm'         / Physical units of calibrated data              
NTOTPIX =              3698880 / Number of potentially usable pixels excl padded
NSATPIX =                    0 / Number of fully saturated pixels in L1 file    
NDATAPIX=              3698880 / Number of usable pixels excl padded/NaN/NSATPIX
DATAMIN =            -0.568117 / [W/m2/sr/nm] Minimum data value                
DATAMAX =              24.1621 / [W/m2/sr/nm] Maximum data value                
DATAMEAN=            0.0974053 / [W/m2/sr/nm] Mean    data value                
DATAMEDN=            0.0624425 / [W/m2/sr/nm] Median  data value                
DATAP01 =           -0.0515195 / [W/m2/sr/nm] 1st  percentile of data values    
DATAP10 =          -0.00531599 / [W/m2/sr/nm] 10th percentile of data values    
DATAP25 =            0.0226444 / [W/m2/sr/nm] 25th percentile of data values    
DATAP75 =             0.139000 / [W/m2/sr/nm] 75th percentile of data values    
DATAP90 =             0.242799 / [W/m2/sr/nm] 90th percentile of data values    
DATAP95 =             0.319297 / [W/m2/sr/nm] 95th percentile of data values    
DATAP98 =             0.444052 / [W/m2/sr/nm] 98th percentile of data values    
DATAP99 =             0.560200 / [W/m2/sr/nm] 99th percentile of data values    
DATARMS =             0.120754 / [W/m2/sr/nm] sqrt(sum((data-DATAMEAN)^2)/N)    
DATANRMS=              1.23970 / Normalised RMS dev: DATARMS/DATAMEAN           
DATAMAD =            0.0843753 / [W/m2/sr/nm] MeanAbsDev sum(abs(data-DATAMEAN))
DATASKEW=              6.08999 / Data skewness                                  
DATAKURT=              662.755 / Data kurtosis                                  
                                                                                
NPACKETS=                  480 / Number of packets with observational data      
LOSTPKTS=                    0 / Number of lost packets w/data, variable keyword
NLOSTCHK=                    0 / Number of lost Final Packets, w/checksum only  
NFAILCHK=                    0 / Number of checksums failed                     
NLOSTPIX=                    0 / Number of lost pixels in L1 file               
NAPRXPLN=                    0 / Number of approximated X-Y planes              
NLOSTPLN=                    0 / Number of lost X-Y planes                      
LOSTBINS=                    0 / Applies only to SHC-compressed data            
                                                                                
PCT_DATA=              100.000 / NDATAPIX/NTOTPIX*100                           
PCT_LOST=              0.00000 / NLOSTPIX/NTOTPIX*100                           
PCT_SATP=              0.00000 / NSATPIX/ NTOTPIX*100                           
                                                                                
**PXBEG1  =                  756 / [pixel] First read-out pixel in dispersion dim.**  
**PXEND1  =                  787 / [pixel] Last  read-out pixel in dispersion dim.**  
**PXBEG2  =                  160 / [pixel] First read-out pixel in X dimension**  
**PXEND2  =                    1 / [pixel] Last  read-out pixel in X dimension**  
**PXBEG3  =                  101 / [pixel] First read-out pixel in Y dimension**  
**PXEND3  =                  868 / [pixel] Last  read-out pixel in Y dimension**  
**PXBEG4  =                    1 / [pixel] First read-out pixel in time dimension**  
**PXEND4  =                    1 / [pixel] Last  read-out pixel in time dimension**  
                                                                                
**NBIN1   =                    1 / Binning factor in dispersion dimension**  
**NBIN2   =                    1 / Binning factor in X dimension**  
**NBIN3   =                    1 / Binning factor in Y dimension**  
**NBIN4   =                    1 / Binning factor in time dimension**  
**NBIN    =                    1 / Total binning factor**                           
                                                                                
COMPRESS= 'Spatial Lossy'      / JPEG Compression description                   
COMP_RAT=              4.00000 / Compression ratio decompressed/compressed      
COMPTYPE=                    6 / Compression type (0-7)                         
COMPPARA=                   64 / Compression amount parameter (0-255)           
SHCFFTID=                    0 / Applies only to SHC-compressed data            
                                                                                
                                                                                
### World Coordinate System (WCS) keywords

WCSNAME = 'Helioprojective-cartesian' / Name of coordinate system               
LONPOLE =              180.000 / [deg] Native longitude of celestial pole       
SPECSYS = 'TOPOCENT'           / Spectral coord. not corrected for S/C velocity 
VELOSYS =              0.00000 / [m/s] Default for SPECSYS='TOPOCENT'           
                                                                                
**CTYPE1  = 'WAVE    '           / Type of 3rd coordinate**                         
**CNAME1  = 'Wavelength'         / Description of 3rd coordinate**                  
**CUNIT1  = 'nm      '           / Units for 3rd coordinate (for CRVAL3, CDELT3)**  
**CRVAL1  =        77.0513370000 / [nm] 3rd coordinate of reference point**         
**CDELT1  =     0.00975170000000 / [nm] Increment of 3rd coord at ref point**       
**CRPIX1  =              25.5000 / [pixel] 3rd pixel index of reference point**     
**PC1_1   =              1.00000 / Default value, no rotation**                     
                                                                                
CTYPE2  = 'HPLN-TAN'           / Type of 1st coordinate                         
CNAME2  = 'Helioprojective longitude (Solar X), increases towards Solar West' / 
CUNIT2  = 'arcsec  '           / Units for 1st coordinate (for CRVAL1, CDELT1)  
CRVAL2  =       -81.5164043137 / [arcsec] 1st coordinate of reference point     
CDELT2  =                    4 / [arcsec] Increment of 1st coord at ref point   
CRPIX2  =              80.5000 / [pixel] 1st pixel index of reference point     
**PC2_2   =       0.999714495423 / Non-default value due to CROTA degrees S/C roll**
**PC2_3   =     0.00655892830316 / Contribution of dim 3 to coord 2 due to roll**   
                                                                                
CTYPE3  = 'HPLT-TAN'           / Type of 2nd coordinate                         
CNAME3  = 'Helioprojective latitude (Solar Y), increases towards Solar North' / 
CUNIT3  = 'arcsec  '           / Units for 2nd coordinate (for CRVAL2, CDELT2)  
CRVAL3  =       -65.8784495825 / [arcsec] 2nd coordinate of reference point     
CDELT3  =        1.09800000000 / [arcsec] Increment of 2nd coord at ref point   
CRPIX3  =              415.500 / [pixel] 2nd pixel index of reference point     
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
