Keywords taken from the header of the first window in the file:
`solo_L3_spice-n-ras_20231028T001206_V01_218104189-001.fits`.

Description of the level 3 keyword header can be found [[here|Level-3-FITS-file-:-Extension-0-(Results)]].

The header of the corresponding level 2 extension can be found [[here|Level-2-FITS-file]].





    SIMPLE  =                    T / Written by IDL:  Thu Aug 14 10:13:23 2025        
    BITPIX  =                  -64 / Number of bits per data pixel                    
    NAXIS   =                    3 / Number of data axes                              
    NAXIS1  =                    5 /                                                  
    NAXIS2  =                  128 /                                                  
    NAXIS3  =                  834 /                                                  
    EXTEND  =                    T / FITS data may contain extensions                 
    DATE    = '2025-08-14T10:13:23.000' /  Date and time of FITS file creation        
                                                                                      
    SOLARNET=                    1 /  Fully/Part/Not SOLARNET compliant (1/0.5/-1)    
    OBS_HDU =                    2 /  HDU contains SOLARNET Type P data               
                                                                                      
    EXTNAME = 'O II 718 - Peak results' /  Extension name                             
    FILENAME= 'solo_L3_spice-n-ras_20231028T001206_V01_218104189-001.fits' /  Filena  
    PARENT  = 'solo_L2_spice-n-ras_20231028T001206_V22_218104189-001.fits' /  Parent  
    LONGSTRN= 'OGIP 1.0'           / The OGIP long string convention may be used.     
                                                                                      
    COMMENT This FITS file may contain long string keyword values that are            
    COMMENT continued over multiple keywords.  This convention uses the  '&'          
    COMMENT character at the end of a string which is then continued                  
    COMMENT on subsequent keywords whose name = 'CONTINUE'.                           
    PARENTXT= 'O II 718 - Peak; ../../../../level2/2023/10/28/solo_L2_spice-n-ras_&'  
    CONTINUE  '20231028T001206_V22_218104189-001.fits&' / Parent filename and         
    CONTINUE  '' / path;extension name                                                
    RESEXT  = 'O II 718 - Peak results' /  Extension name of results                  
    DATAEXT = 'O II 718 - Peak; ../../../../level2/2023/10/28/solo_L2_spice-n-ras_&'  
    CONTINUE  '20231028T001206_V22_218104189-001.fits' / Extension name of data       
    INCLEXT = '        '           / Extension name of includes                       
    CONSTEXT= '        '           / Extension name of constants                      
    RESIDEXT= '        '           / Extension name of residuals                      
    SIGMADAT= 'sqrt(RADCAL*GAIN*NOISEFAC^2*(DATA>0) + DARKSUBF*NBIN*(READNOIS^2 + &'  
    CONTINUE  'DARKCURR*XPOSURE) / RADCAL' /  Function to calculate sigma from data   
                                                                                      
    XTYPE1  = 'WAVE    '           /  Type of 1st dim absorbed by analysis            
    XDIMEN1 =                    3 /  Number (starting at 1) of 1st dim absorbed by   
    NWIN    =                    8 /  Number of windows                               
    WINNO   =                    0 /  Win no (starting at 0) within this study in th  
    LEVEL   = 'L3      '           /  Data processing level                           
    VERSION =                    1 /  File version number                             
    DATE-BEG= '2023-10-28T00:12:06.233' /  Beginning of data acquisition              
    INSTRUME= 'SPICE   '           /  Instrument name                                 
    OBSRVTRY= 'Solar Orbiter'      /  Observatory name                                
    CREATOR = 'SDP-SPICE'          /  Name of creator                                 
                                                                                      
                                                                                      
               -------------------------------------                                  
               | Keywords describing the whole ANA |                                  
               -------------------------------------                                  
    ANA_NCMP=                    2 /  Number of fit components                        
                                                                                      
                                                                                      
               ---------------------------------------                                
               | Keywords describing fit component 1 |                                
               ---------------------------------------                                
    CMPTYP1 = 'Gaussian'           /  Type of fit component 1                         
    CMPNAM1 = 'O II 71.85 nm'      /  Name of fit component 1                         
    CMPSTR1 = 'g       '           /  Function string of fit component 1              
    CMPDES1 = 'This component is a single Gaussian, with three parameters,;intensi&'  
    CONTINUE  'ty, position, and width.;The line position is described as a veloci&'  
    CONTINUE  'ty shift in km/s ;relative to the rest wavelength of this line take&'  
    CONTINUE  'n from the SPICE line list (~71.849998).;NOTE: Having a positive li&'  
    CONTINUE  'near transformation A coefficient;means that redshifts correspond t&'  
    CONTINUE  'o a positive velocity, and;a negative A works the other way around.&'  
    CONTINUE  '' /  Description of fit component 1                                    
    CMPMUL1 =                    0 /  Indicates whether component is multiplicative   
    CMPINC1 =                    1 /  Indicates whether component is included in fit  
    CMP_NP1 =                    3 /  Number of parameters in fit component 1         
    PNAME1A = 'intensity'          /  Name of parameter a for component 1             
    PUNIT1A = 'W m-2 sr-1 nm-1'    /  Phys. unit of parameter a for component 1       
    PDESC1A = 'This parameter describes the amplitude of the Gaussian, in the same&'  
    CONTINUE  ';units as the data being fitted&' / Description of parameter a for     
    CONTINUE  '' / component 1                                                        
    PINIT1A =             0.152019 /  Initial value of parameter a for component 1    
    PMAX1A  =              15.2019 /  Maximum value of parameter a for component 1    
    PMIN1A  =              0.00000 /  Minimum value of parameter a for component 1    
    PTRA1A  =              1.00000 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB   
    PTRB1A  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB   
    PCONS1A =                    0 /  1 if parameter a for component 1 is constant    
    PNAME1B = 'velocity'           /  Name of parameter b for component 1             
    PUNIT1B = 'km/s    '           /  Phys. unit of parameter b for component 1       
    PDESC1B = 'The line position is described as a velocity shift in km/s ;relativ&'  
    CONTINUE  'e to the rest wavelength of this line taken from the SPICE line lis&'  
    CONTINUE  't (~71.849998).;NOTE: Having a positive linear transformation A coe&'  
    CONTINUE  'fficient;means that redshifts correspond to a positive velocity, an&'  
    CONTINUE  'd;a negative A works the other way around.&' / Description of          
    CONTINUE  '' / parameter b for component 1                                        
    PINIT1B =              0.00000 /  Initial value of parameter b for component 1    
    PMAX1B  =              150.008 /  Maximum value of parameter b for component 1    
    PMIN1B  =             -150.008 /  Minimum value of parameter b for component 1    
    PTRA1B  =          0.000239500 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB   
    PTRB1B  =              71.8500 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB   
    PCONS1B =                    0 /  1 if parameter b for component 1 is constant    
    PNAME1C = 'width   '           /  Name of parameter c for component 1             
    PUNIT1C = 'km/s    '           /  Phys. unit of parameter c for component 1       
    PDESC1C = 'The width of the Gaussian.;Described as the FWHM, when a = 0.5/sqrt&'  
    CONTINUE  '(2*alog(2)) = 0.4246609,;(default), or simply as the w in exp( - (d&'  
    CONTINUE  'eltax/w)^2 * 0.5 ) ;when a = 1&' / Description of parameter c for      
    CONTINUE  '' / component 1                                                        
    PINIT1C =            0.0565599 /  Initial value of parameter c for component 1    
    PMAX1C  =             0.126560 /  Maximum value of parameter c for component 1    
    PMIN1C  =            0.0565599 /  Minimum value of parameter c for component 1    
    PTRA1C  =             0.424661 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB   
    PTRB1C  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB   
    PCONS1C =                    0 /  1 if parameter c for component 1 is constant    
                                                                                      
                                                                                      
               ---------------------------------------                                
               | Keywords describing fit component 2 |                                
               ---------------------------------------                                
    CMPTYP2 = 'Polynomial'         /  Type of fit component 2                         
    CMPNAM2 = 'Background'         /  Name of fit component 2                         
    CMPSTR2 = 'p0      '           /  Function string of fit component 2              
    CMPDES2 = 'This component is a polynomial of degree 0' /  Description of fit com  
    CMPMUL2 =                    0 /  Indicates whether component is multiplicative   
    CMPINC2 =                    1 /  Indicates whether component is included in fit  
    CMP_NP2 =                    1 /  Number of parameters in fit component 2         
    PNAME2A = 'c0      '           /  Name of parameter a for component 2             
    PUNIT2A = 'W m-2 sr-1 nm-1'    /  Phys. unit of parameter a for component 2       
    PDESC2A = 'This is the coefficient for x^0' /  Description of parameter a for co  
    PINIT2A =           0.00408622 /  Initial value of parameter a for component 2    
    PMAX2A  =              30000.0 /  Maximum value of parameter a for component 2    
    PMIN2A  =             -100.000 /  Minimum value of parameter a for component 2    
    PTRA2A  =              1.00000 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB   
    PTRB2A  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB   
    PCONS2A =                    0 /  1 if parameter a for component 2 is constant    
                                                                                      
                                                                                      
               ---------------------------------------                                
               | Keywords describing fit component 3 |                                
               ---------------------------------------                                
    CMPTYP3 = 'Polynomial'         /  Type of component 3                             
    CMPNAM3 = 'Error of fit curve (Chi^2)' /  Name of component 3                     
    CMP_NP3 =                    1 /  Number of parameters in component 3             
    PNAME3A = 'Chi^2   '           /  Name of parameter a for component 3             
                                                                                      
                                                                                      
               ------------------------------------------                             
               | World Coordinate System (WCS) keywords |                             
               ------------------------------------------                             
    WCSNAME = 'Helioprojective-cartesian' /  Name of coordinate system                
    LONPOLE =        180.000000000 /                                                  
    SPECSYS = 'TOPOCENT'           /  Spectral coord. not corrected for S/C velocity  
    VELOSYS =        0.00000000000 /  [m/s] Default for SPECSYS='TOPOCENT'            
                                                                                      
    CTYPE1  = 'FIT PARAMETER'      /  Type of 1st coordinate                          
    CNAME1  = 'Parameter'          /  Name of 1st coordinate                          
    CUNIT1  = '        '           /  Units for 1st coordinate (for CRVAL1, CDELT1)   
    CRVAL1  =              1.00000 /  [] 1st coordinate of reference point            
    CDELT1  =              1.00000 /  [] Increment of 1st coord at ref point          
    CRPIX1  =              1.00000 /  [pixel] 1st pixel index of reference point      
    PC1_1   =        1.00000000000 /  Contribution of dim 1 to coord 1                
                                                                                      
    CTYPE2  = 'HPLN-TAN'           /  Type of 2nd coordinate                          
    CNAME2  = 'Helioprojective longitude (Solar X), increases towards Solar West' /   
    CUNIT2  = 'arcsec  '           /  Units for 2nd coordinate (for CRVAL2, CDELT2)   
    CRVAL2  =        225.047697724 /  [arcsec] 2nd coordinate of reference point      
    CDELT2  =        4.00000000000 /  [arcsec] Increment of 2nd coord at ref point    
    CRPIX2  =        64.5000000000 /  [pixel] 2nd pixel index of reference point      
    PC2_2   =       0.999801117996 /  Contribution of dim 2 to coord 2                
    PC2_3   =    -0.00547436178853 /  Contribution of dim 3 to coord 2                
                                                                                      
    CTYPE3  = 'HPLT-TAN'           /  Type of 3rd coordinate                          
    CNAME3  = 'Helioprojective latitude (Solar Y), increases towards Solar North' /   
    CUNIT3  = 'arcsec  '           /  Units for 3rd coordinate (for CRVAL3, CDELT3)   
    CRVAL3  =        288.671950179 /  [arcsec] 3rd coordinate of reference point      
    CDELT3  =        1.09800000000 /  [arcsec] Increment of 3rd coord at ref point    
    CRPIX3  =        417.500000000 /  [pixel] 3rd pixel index of reference point      
    PC3_2   =      0.0726522047177 /  Contribution of dim 2 to coord 3                
    PC3_3   =       0.999801117996 /  Contribution of dim 3 to coord 3                
                                                                                      
    CTYPE4  = 'UTC     '           /  Type of 4th coordinate                          
    CNAME4  = 'Time (Degenerate Dimension)' /  Name of 4th coordinate                 
    CUNIT4  = 's       '           /  Units for 4th coordinate (for CRVAL4, CDELT4)   
    CRVAL4  =        639.850000000 /  [s] 4th coordinate of reference point           
    CDELT4  =        1.00000000000 /  [s] Increment of 4th coord at ref point         
    CRPIX4  =        1.00000000000 /  [pixel] 4th pixel index of reference point      
    PC4_2   =       -10.0000000000 /  Contribution of dim 2 to coord 4                
    PC4_4   =        1.00000000000 /  Contribution of dim 4 to coord 4                
                                                                                      
    BTYPE   = 'Fit Parameter'      /  Type of data                                    
    UCD     = 'stat.fit.param'     /  Unified Content Descriptors v1.23               
    BUNIT   = '        '           /  Units of the data                               
                                                                                      
                                                                                      
               ----------------------------                                           
               | Project-related keywords |                                           
               ----------------------------                                           
    RADCAL  =        54.6801261664 /  [DN/(W m-2 sr-1 nm-1)] Radiometric calibration  
    GAIN    =              3.58000 /  [DN/photon] Camera conversion gain              
    NOISEFAC=              1.00000 /  [] Intensifier noise factor                     
    READNOIS=              6.90000 /  [DN] Readout noise                              
    DARKCURR=             0.890000 /  [DN/s] Dark current                             
    DARKSUBF=                    2 /  [] Dark subtraction noise factor                
                                                                                      
                                                                                      
                                                                                      
               --------------------                                                   
               | Processing steps |                                                   
               --------------------                                                   
    PRSTEP1 = 'COMPRESSION'        /   Type of processing, step 1                     
    PRPROC1 = 'JPEG Compression (On-board)' /   Name of procedure, step 1             
    PRSTEP2 = 'TELEMETRY-PARSING'  /   XML decoding, decompression if applicable, et  
    PRPROC2 = 'spice_process_telemetry.pro' /   Name of procedure, step 2             
    PRPVER2 = '03.07.00'           /   Version of procedure, step 2                   
    PRLIB2A = 'uio-spice-pipeline/telemetry_parsing' /   Library containing PRPROC2   
    PRVER2A = '4681    '           /   UiO SVN revision number of PRLIB2A (2024-08-0  
    PRSTEP3 = 'PIXEL-LEVEL-OFFSET-SUBTRACTION' /   Type of processing, step 3         
    PRPROC3 = 'spice_file_to_oslo_fits.pro' /   Name of procedure, step 3             
    PRPVER3 = '4633    '           /   UiO SVN revision number of PRPROC3 (2024-07-0  
    PRLIB3A = 'uio-spice-pipeline' /   Software library containing PRPROC3            
    PRVER3A = '4777    '           /   UiO SVN revision number of PRLIB3 (2024-09-06  
    PRSTEP4 = 'SPATIAL-COORDINATE-CALCULATION' /   Type of processing                 
    PRPROC4 = 'get_sunspice_hpc_point.pro' /   Proc. returning s/c helioproj. coords  
    PRPVER4 =                60067 /   Mod. julday of PRPROC4 (2023-05-03)            
    PRPARA4 = 'correction = "lt+s"' /   Correct for velocity aberration               
    PRREF4  = 'spk="solo_ANC_soc-orbit-stp_20200210-20301120_327_V1_00367_V01.bsp"&'  
    CONTINUE  ',spk_date = "2024-08-21"                                           &'  
    CONTINUE  ',ck="solo_ANC_soc-flown-att_20231027T164551-20231028T204439_V01.bc"&'  
    CONTINUE  ',ck_date  = "2023-10-29"                                           &'  
    CONTINUE  '' /   Name and date of loaded ephemeris (spk) and attitude (ck) files  
    PRLIB4A = '$SSW/packages/sunspice/idl/' /   Software library containing PRPROC4   
    PRVER4A =                60345 /   Mod. julday of PRLIB4A (2024-02-05)            
    PRSTEP5 = 'SPATIAL-COORDINATE-CORRECTION' /   Type of processing, step 5          
    PRPROC5 = 'correct_spice_offset_relative_to_spacecraft.pro' /   Name of procedur  
    PRPVER5 = '3.0     '           /   Version of procedure, step 5                   
    PRREF5  = 'delta_instrument_x = -79,                                          &'  
    CONTINUE  'delta_instrument_y = -45                                           &'  
    CONTINUE  '' /   [arcsec] constant SPICE vs spacecraft offset                     
    PRLIB5A = 'uio-spice-pipeline' /   Software library containing PRPROC5            
    PRVER5A = '4777    '           /   UiO SVN revision number of PRLIB5A (2024-09-0  
    PRSTEP6 = 'DARK-SUBTRACTION                                                   '   
    PRPROC6 = 'spice_prep_dark_offset_correction.pro                              '   
    PRPVER6 = '3.1                                                                '   
    PRREF6  = 'dark = "combined_dark_10s_ID1_V01",                                &'  
    CONTINUE  'constituent_darks = "218103844-000,                                &'  
    CONTINUE  '218103844-001,                                                     &'  
    CONTINUE  '218103844-002,                                                     &'  
    CONTINUE  '218103844-003,                                                     &'  
    CONTINUE  '218103844-004,                                                     &'  
    CONTINUE  '218103844-005,                                                     &'  
    CONTINUE  '218103844-006,                                                     &'  
    CONTINUE  '218103844-007,                                                     &'  
    CONTINUE  '218103844-008,                                                     &'  
    CONTINUE  '218103844-009",                                                    &'  
    CONTINUE  'constituent_darks_date = "2023-09-29"                              &'  
    CONTINUE  '' /   Additional info, step 6                                          
    PRLIB6A = 'uio-spice-pipeline/calibration                                     '   
    PRVER6A = '4763    '           /   Version of software library (2024-09-03)       
    PRSTEP7 = 'FLATFIELDING                                                       '   
    PRPROC7 = 'spice_prep_flat_field_correction.pro                               '   
    PRPVER7 = '1.6                                                                '   
    PRREF7  = 'flat = "ground-calibration flat field"                             '   
    PRLIB7A = 'uio-spice-pipeline/calibration                                     '   
    PRVER7A = '4763    '           /   Version of software library (2024-09-03)       
    PRSTEP8 = 'BURN-IN-CORRECTION                                                 '   
    PRPROC8 = 'spice_prep_burnin_correction.pro                                   '   
    PRPVER8 = '1.4                                                                '   
    PRREF8  = 'burn_in_correction_data_version = "2024-08-28",                    &'  
    CONTINUE  'burn_in_correction_defined_for_this_hdu = 0                        &'  
    CONTINUE  '' /   Additional info, step 8                                          
    PRLIB8A = 'uio-spice-pipeline/calibration                                     '   
    PRVER8A = '4763    '           /   Version of software library (2024-09-03)       
    PRSTEP9 = 'SPATIAL-SPECTRAL-DISTORTION-CORRECTION                             '   
    PRPROC9 = 'spice_prep_distortion_correction.pro                               '   
    PRPVER9 = '4.0                                                                '   
    PRLIB9A = 'uio-spice-pipeline/calibration                                     '   
    PRVER9A = '4763    '           /   Version of software library (2024-09-03)       
    PRREF9  = 'distortion_correction_matrix_version = "2024-07-04",               &'  
    CONTINUE  'lambda_vs_temperature_correction_version = "2024-04-18"            &'  
    CONTINUE  '' /   Additional info, step 9                                          
    PRSTEP10= 'RADIOMETRIC-CALIBRATION                                            '   
    PRPROC10= 'spice_prep_radiometric_calibration.pro                             '   
    PRPVER10= '3.0                                                                '   
    PRREF10 = 'method = "based on comparison to QS SUMER spectrum",               &'  
    CONTINUE  'response_file_version = "2024-08-28",                              &'  
    CONTINUE  'interpolated_sw_response = 0.39173999                              &'  
    CONTINUE  '' /   Additional info, step 10                                         
    PRLIB10A= 'uio-spice-pipeline/calibration                                     '   
    PRVER10A= '4763    '           /   Version of software library (2024-09-03)       
                                                                                      
    PRSTEP11= 'PEAK-FINDING'       /  Processing step type, step 11                   
    PRPROC11= 'spice_line_list'    /  Name of procedure performing PRSTEP11           
    PRPVER11=                    3 /  Version of procedure PRPROC11                   
    PRLIB11 = 'solarsoft/so/spice/idl/quicklook' /  Software library containing PRPR  
                                                                                      
    PRSTEP12= 'LINE-FITTING'       /  Processing step type, step 12                   
    PRPROC12= 'spice_data::create_l3_file' /  Name of procedure performing PRSTEP12   
    PRPVER12=                   11 /  Version of procedure PRPROC12                   
    PRLIB12 = 'solarsoft/so/spice/idl/quicklook' /  Software library containing PRPR  
    PRPARA12= 'LINE_LIST = 1,                                                     &'  
    CONTINUE  'MASKING   = 1,                                                     &'  
    CONTINUE  'FITTING   = 1,                                                     &'  
    CONTINUE  'POSITION  = 0,                                                     &'  
    CONTINUE  'VELOCITY  = -999,                                                  &'  
    CONTINUE  'POSSIBLE_MANUAL_EDITING = 0' /  Parameters for PRPROC12                
    PRENV2  = 'Kernel: Linux                                                      &'  
    CONTINUE  'Kernel release number: 5.14.0-362.24.1.el9_3.x86_64                &'  
    CONTINUE  'Architecture: x86_64                                               &'  
    CONTINUE  'Host name: astro-sdc-fs2.uio.no                                    &'  
    CONTINUE  'OS: Red Hat Enterprise Linux 9.4 (Plow)                            &'  
    CONTINUE  'CPU: Intel(R) Xeon(R) Silver 4214R CPU @ 2.40GHz                   &'  
    CONTINUE  'IDL 8.9.0 (Jun 07 2023 (452795)), memory bits: 64, file offset bits&'  
    CONTINUE  ': 64      ' /   Hardware and software                                  
    COMMENT FITS (Flexible Image Transport System) format is defined in 'Astronomy    
    COMMENT and Astrophysics', volume 376, page 359; bibcode 2001A&A...376..359H      
    HISTORY process_request.pro                                                       
    HISTORY spice_process_telemetry.pro                                               
    HISTORY spice_l0_to_l1.pro                                                        
    HISTORY spice_prep.pro                                                            
    HISTORY ANA:  > PRIVATE_TEST_L3_SIGMA > SPICE_DATA::CREATE_L3_FILE                
    END                                                                               
