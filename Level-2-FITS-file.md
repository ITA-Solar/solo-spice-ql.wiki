
The header of the corresponding level 3 extension can be found [[here|Level-3-FITS-file-:-Extension-0-:-Example]].


    SIMPLE  =                    T / Written by IDL:  Fri Sep  6 16:21:48 2024        
    BITPIX  =                  -32 / Real*4 (floating point)                          
    NAXIS   =                    4 / Number of dimensions                             
    NAXIS1  =                  128 / Number of slit positions (x)                     
    NAXIS2  =                  834 / Number of pixels along slit (y)                  
    NAXIS3  =                   50 / Number of pixels in dispersion dimension         
    NAXIS4  =                    1 / Number of exposures per slit position (time)     
    EXTEND  =                    T /  FITS dataset may contain extensions             
    DATE    = '2024-09-09T01:55:29' / Date and time of FITS file creation             
                                                                                      
    EXTNAME = 'O II 718 - Peak'    / Extension name                                   
    FILENAME= 'solo_L2_spice-n-ras_20231028T001206_V22_218104189-001.fits' / Filenam  
                                                                                      
                                                                                      
               --------------------------------------------------------               
               | Study parameters valid for all Obs-HDUs in this file |               
               --------------------------------------------------------               
    STUDYTYP= 'Raster  '           / Sit-and-stare, Raster or Single Exposure         
    STUDYDES= 'AR Heating Medium Raster' / Study description                          
    STUDY   = 'SCI_AR-HEATING_SC_SL04_9.7S_FF' / SPICE Study name                     
    OBS_MODE= 'SCI_AR-HEATING_SC_SL04_9.7S_FF' / = STUDY                              
    OBS_TYPE= 'UMoa    '           / Unique code for OBS_MODE                         
    AUTHOR  = 'Tim Grundy'         / Author of study                                  
    OBS_ID  = 'SSPI_130D_RSC_111_UMoa_11n' / SOC Observation ID                       
    SPIOBSID=            218104189 / SPICE Observation ID (hex d00017d)               
    OBS_DESC= 'Medium raster measurement series from SOOP template' / Observation de  
    PURPOSE = 'Science '           / Purpose of study (Science/Calibration/Checkout)  
    READMODE= 'Destructive'        / Destructive or non-destructive                   
    TRIGGERD= 'none    '           / Event that triggered observation                 
    OBJECT  = 'Sun     '           / Type of object observed                          
    TARGET  = 'on disk, North West' / Coarse human interpretable pointing info        
    SOOPNAME= 'R_SMALL_HRES_MCAD_AR-Heating' / SOOP Campaign name(s)                  
    SOOPTYPE= 'RSC     '           / SOOP Campaign name code(s)                       
    STP     =                  281 / SoLO Short-Term Plan number                      
    SETFILE = 'flt17-study-set.xml' / Study Set (study definitions) filename          
    SETVER  =                   26 / Study Set version                                
    APID    =                 1404 / Application Process ID                           
    NRASTERS=                    6 / Number of planned rasters for this SPIOBSID      
    RASTERNO=                    1 / Raster number (starting at 0)                    
    STUDY_ID=                    6 / On-board Study ID slot (0-63)                    
    MISOSTUD=                 2148 / Ground study ID used in MISO planning tool       
    XSTART  =                  316 / [arcsec] Slit instr. x rel. to instr. boresight  
    XPOSURE =              9.70000 / [s] Total effective exposure time                
    FOCUSPOS=                12552 / Focus position                                   
                                                                                      
    POINT_ID= '00004030'           / SVO pointing ID                                  
    MOSAICID= '        '           / Blank when study is not a mosaic                 
    SVO_SEP1= 'INSTRUME,PURPOSE,SOOPNAME,STUDY,SPIOBSID' / SVO very fine split level  
    SVO_SEP2= 'INSTRUME,PURPOSE,SOOPNAME,STUDY' / SVO fine split level                
    SVO_SEP3= 'INSTRUME,PURPOSE,SOOPNAME' / SVO medium split level                    
    SVO_SEP4= 'INSTRUME'           / SVO coarse split level                           
    SVO_GRP = '218104189'          / SVO file group ID = string(SPIOBSID)             
                                                                                      
    NWIN    =                    8 / Total number of windows in this file             
    NWIN_PRF=                    8 / Number of windows not Dumbbell or Intensity      
    NWIN_DUM=                    0 / Number of Dumbbell windows                       
    NWIN_INT=                    0 / Number of Intensity-windows                      
    NWIN_ORG=                   11 / Number of windows before merging adjacent win.   
                                                                                      
    PXCOV3  = '209-240, 695-726, 752-783, 924-963, 1083-1114, 1137-1168, 1795-1826&'  
    CONTINUE  ', 1281-1336&' / [pixel] All PXBEG3-PXEND3, after merging adjacent      
    CONTINUE  '' / windows                                                            
    WAVECOV = '71.607338-72.094923, 76.258899-76.746484, 76.795242-77.282827, 78.4&'  
    CONTINUE  '23776-78.989375, 97.07177-97.418198, 97.533674-97.860856, 103.01878&'  
    CONTINUE  '-103.34597, 98.746172-99.28506&' / [nm] All WAVEMIN-WAVEMAX, after     
    CONTINUE  '' / merging adjacent windows                                           
                                                                                      
                                                                                      
               ------------------------------------------------------                 
               | Other keywords valid for all Obs-HDUs in this file |                 
               ------------------------------------------------------                 
    TIMESYS = 'UTC     '           / TIMESYS included for readability                 
    DATEREF = '2023-10-28T00:12:06.233' / [UTC] Zero point of time coordinate         
    DATE-BEG= '2023-10-28T00:12:06.233' / [UTC] Beginning of data acquisition         
    DATE-OBS= '2023-10-28T00:12:06.233' / [UTC] Equals DATE-BEG                       
    DATE-AVG= '2023-10-28T00:22:46.231' / [UTC] Data acquisition midpoint             
    DATE-END= '2023-10-28T00:33:25.934' / [UTC] End of data acquisition               
    SEQ_BEG = '2023-10-27T23:50:32' / [UTC] Approximated start of observation series  
    TELAPSE =        1279.70099998 / [s] Elapsed time between beg. and end of acqu.   
    OBT_BEG =        751766926.002 / Start acquisition time in OBT                    
    LEVEL   = 'L2      '           / Data processing level                            
    CREATOR = 'SDP-SPICE'          / Name of pipeline                                 
    ORIGIN  = 'University of Oslo' / Name of institution                              
    VERS_SW = '4777    '           / UiO SVN revision number of L1 pipeline           
    VERS_CAL= '4763    '           / UiO SVN revision number of L2 calibration sw     
    VERSION = '22      '           / Incremental file version number                  
    OBSRVTRY= 'Solar Orbiter'      / Observatory Name                                 
    INSTRUME= 'SPICE   '           / Instrument name                                  
    CROTA   =        1.14272721784 / [deg] S/C counter-clockwise roll rel to Solar N  
                                                                                      
    COMPLETE= 'C       '           / Complete data set, all windows combined          
    PCT_CMPL=              100.000 / Completeness of data set, all windows combined   
                                                                                      
                                                                                      
               -------------------------------------                                  
               | STUDYFLG and its derived keywords |                                  
               -------------------------------------                                  
    STUDYFLG=                    0 / Study flags                                      
    NOSPECTR=                    0 / Applies only to dumbbells                        
    CALMODE =                    0 / Applies only to full frame readouts              
    DBLEXP  =                    0 / If set, double exposure is enabled               
    DBLEXPNO=                    0 / Applies only when DBLEXP=1                       
    DARKMAP =                    0 / If set, a dark map was subtracted on-board       
    BLACKLEV=                    0 / If set, a bias frame was subtracted on-board     
                                                                                      
                                                                                      
               -------------------------------------------------                      
               | Keywords valid for this HDU (O II 718 - Peak) |                      
               -------------------------------------------------                      
    WIN_TYPE= 'Narrow-slit Spectral' / Description of window type                     
    DATAPROD= 'Narrow-slit Spectral Raster' / WIN_TYPE+STUDYTYP                       
    TELESCOP= 'SOLO/SPICE/SW'      / Telescope/Sensor name/Detector array name        
    DETECTOR= 'SW      '           / Detector array name                              
    WINNO   =                    0 / Window number (starting at 0) within this file   
    WINTABID=                  116 / Index in on-board window data table (0-255)      
    MISOWIN =                 2910 / Ground window ID used in MISO planning tool      
    WINSHIFT=                   -5 / [pixel] Win redshift rel to win 2910 base pos.   
    SLIT_ID =                    2 / Slit ID (0-3)                                    
    SLIT_WID=                    4 / [arcsec] Slit width                              
    DUMBBELL=                    0 / 0/1/2: not a dumbbell/lower dumbbel/upper dumbb  
                                                                                      
    WAVEUNIT=                   -9 / Power of 10 by which the metre is multiplied     
    WAVEREF = 'vacuum  '           / Wavelengths are given in vacuum                  
    WAVEMIN =        71.6073379460 / [nm] Left edge of first read detector pixel      
    WAVEMAX =        72.0949229460 / [nm] Right edge of last read detector pixel      
    WINWIDTH=       0.487585000000 / [nm] Window width                                
                                                                                      
    BTYPE   = 'Spectral Radiance'  / Type of data                                     
    UCD     = 'phot.radiance;em.line' / Unified Content Descriptors v1.23             
    BUNIT   = 'W m-2 sr-1 nm-1'    / Physical units of calibrated data                
                                                                                      
    NTOTPIX =              3019392 / Number of potentially usable pixels excl padded  
    NDATAPIX=              3019392 / Number of usable pixels excl padded/NaN/NSATPIX  
    NSATPIX =                    0 / Number of pixels set to NaN due to saturation    
    NLOSTPIX=                    0 / Number of NaN pix excl. padded and saturated     
    NAPRXPIX=                    0 / Number of approx. pix. b.f. geo. corr., now NaN  
                                                                                      
    PCT_DATA=              100.000 / NDATAPIX/NTOTPIX*100                             
    PCT_SATP=              0.00000 / NSATPIX/ NTOTPIX*100                             
    PCT_LOST=              0.00000 / NLOSTPIX/NTOTPIX*100                             
    PCT_APRX=              0.00000 / NAPRXPIX/NTOTPIX*100                             
                                                                                      
    DATAMIN =             -4.27359 / [W m-2 sr-1 nm-1] Minimum data value             
    DATAMAX =              23.3298 / [W m-2 sr-1 nm-1] Maximum data value             
    DATAMEAN=      0.0387329657356 / [W m-2 sr-1 nm-1] Mean    data value             
    DATAMEDN=            0.0191005 / [W m-2 sr-1 nm-1] Median  data value             
    DATAP01 =            -0.337167 / [W m-2 sr-1 nm-1] 1st  percentile of data value  
    DATAP10 =            -0.165672 / [W m-2 sr-1 nm-1] 10th percentile of data value  
    DATAP25 =           -0.0787950 / [W m-2 sr-1 nm-1] 25th percentile of data value  
    DATAP75 =             0.129689 / [W m-2 sr-1 nm-1] 75th percentile of data value  
    DATAP90 =             0.258921 / [W m-2 sr-1 nm-1] 90th percentile of data value  
    DATAP95 =             0.364667 / [W m-2 sr-1 nm-1] 95th percentile of data value  
    DATAP98 =             0.522943 / [W m-2 sr-1 nm-1] 98th percentile of data value  
    DATAP99 =             0.652577 / [W m-2 sr-1 nm-1] 99th percentile of data value  
    DATARMS =       0.197035915632 / [W m-2 sr-1 nm-1] sqrt(sum((data-DATAMEAN)^2)/N  
    DATANRMS=        5.08703405201 / Normalised RMS dev: DATARMS/DATAMEAN             
    DATAMAD =       0.138543988634 / [W m-2 sr-1 nm-1] sum(abs(data-DATAMEAN))/N      
    DATASKEW=        3.78789543692 / Data skewness                                    
    DATAKURT=        218.098497850 / Data kurtosis                                    
                                                                                      
    PXBEG1  =                  128 / [pixel] First read-out pixel in X dimension      
    PXEND1  =                    1 / [pixel] Last  read-out pixel in X dimension      
    PXBEG2  =                  101 / [pixel] First read-out pixel in Y dimension      
    PXEND2  =                  868 / [pixel] Last  read-out pixel in Y dimension      
    PXBEG3  =                  209 / [pixel] First read-out pixel in dispersion dim.  
    PXEND3  =                  240 / [pixel] Last  read-out pixel in dispersion dim.  
    PXBEG4  =                    1 / [pixel] First read-out pixel in time dimension   
    PXEND4  =                    1 / [pixel] Last  read-out pixel in time dimension   
                                                                                      
    NBIN1   =                    1 / Binning factor in X dimension                    
    NBIN2   =                    1 / Binning factor in Y dimension                    
    NBIN3   =                    1 / Binning factor in dispersion dimension           
    NBIN4   =                    1 / Binning factor in time dimension                 
    NBIN    =                    1 / Total binning factor                             
                                                                                      
    COMPRESS= 'Spatial Lossy'      / JPEG Compression description                     
    COMP_RAT=              4.00000 / Compression ratio decompressed/compressed        
    COMPQUAL=             0.250000 / Compression ratio compressed/decompressed        
    COMPTYPE=                    6 / Compression type (0-7)                           
    COMPPARA=                   64 / Compression amount parameter (0-255)             
    SHCFFTID=                    0 / Applies only to SHC-compressed data              
    COMP_ALG= 'Lossy/Spatial Lossy/4/6/64' / Lossy/COMP(RESS/_RAT/TYPE/PARA)          
                                                                                      
                                                                                      
               ------------------------------------------                             
               | World Coordinate System (WCS) keywords |                             
               ------------------------------------------                             
    WCSNAME = 'Helioprojective-cartesian' / Name of coordinate system                 
    LONPOLE =              180.000 / [deg] Native longitude of celestial pole         
    SPECSYS = 'TOPOCENT'           / Spectral coord. not corrected for S/C velocity   
    VELOSYS =              0.00000 / [m/s] Default for SPECSYS='TOPOCENT'             
                                                                                      
    CTYPE1  = 'HPLN-TAN'           / Type of 1st coordinate                           
    CNAME1  = 'Helioprojective longitude (Solar X), increases towards Solar West' /   
    CUNIT1  = 'arcsec  '           / Units for 1st coordinate (for CRVAL1, CDELT1)    
    CRVAL1  =        225.047697724 / [arcsec] 1st coordinate of reference point       
    CDELT1  =              4.00000 / [arcsec] Increment of 1st coord at ref point     
    CRPIX1  =              64.5000 / [pixel] 1st pixel index of reference point       
    PC1_1   =       0.999801117996 / Non-default value due to CROTA degrees S/C roll  
    PC1_2   =    -0.00547436178853 / Contribution of dim 2 to coord 1 due to roll     
    CRDER1  =       0.109827719388 / [arcsec] Mean stddev of Solar X                  
    CWERR1  =        3.10698348727 / [arcsec] Max absolute distortion, Solar X        
    CWDIS1  = 'Lookup  '           / Type of WCS distortion correction                
    DW1     = 'EXTVER: 1'          / Extension version                                
    DW1     = 'NAXES: 1'           / Axes in the distorion array                      
    DW1     = 'AXIS.1: 1'          / Correction of Solar X                            
    DW1     = 'ASSOCIATE: 1'       / Association stage is pixel coordinates           
    DW1     = 'APPLY: 6'           / Application stage is world coordinates           
                                                                                      
    CTYPE2  = 'HPLT-TAN'           / Type of 2nd coordinate                           
    CNAME2  = 'Helioprojective latitude (Solar Y), increases towards Solar North' /   
    CUNIT2  = 'arcsec  '           / Units for 2nd coordinate (for CRVAL2, CDELT2)    
    CRVAL2  =        288.671950179 / [arcsec] 2nd coordinate of reference point       
    CDELT2  =        1.09800000000 / [arcsec] Increment of 2nd coord at ref point     
    CRPIX2  =              417.500 / [pixel] 2nd pixel index of reference point       
    PC2_1   =      0.0726522047177 / Contribution of dim 1 to coord 2 due to roll     
    PC2_2   =       0.999801117996 / Non-default value due to CROTA degrees S/C roll  
    CRDER2  =       0.105430649041 / [arcsec] Mean stddev of Solar Y                  
    CWERR2  =        1.01323373258 / [arcsec] Max absolute distortion, Solar Y        
    CWDIS2  = 'Lookup  '           / Type of WCS distortion correction                
    DW2     = 'EXTVER: 2'          / Extension version                                
    DW2     = 'NAXES: 1'           / Axes in the distorion array                      
    DW2     = 'AXIS.1: 1'          / Correction of Solar Y                            
    DW2     = 'ASSOCIATE: 1'       / Association stage is pixel coordinates           
    DW2     = 'APPLY: 6'           / Application stage is world coordinates           
                                                                                      
    CTYPE3  = 'WAVE    '           / Type of 3rd coordinate                           
    CNAME3  = 'Wavelength'         / Description of 3rd coordinate                    
    CUNIT3  = 'nm      '           / Units for 3rd coordinate (for CRVAL3, CDELT3)    
    CRVAL3  =        71.8511304460 / [nm] 3rd coordinate of reference point           
    CDELT3  =     0.00975170000000 / [nm] Increment of 3rd coord at ref point         
    CRPIX3  =              25.5000 / [pixel] 3rd pixel index of reference point       
    PC3_3   =              1.00000 / Default value, no rotation                       
                                                                                      
    CTYPE4  = 'UTC     '           / Type of 4th coordinate                           
    CNAME4  = 'Time (Degenerate Dimension)' / Description of 4th coordinate           
    CUNIT4  = 's       '           / Units for 4th coordinate (for CRVAL4, CDELT4)    
    CRVAL4  =        639.850000000 / [s] 4th coord of ref point, relative to DATEREF  
    CDELT4  =        1.00000000000 / [s] Degenerate dimension; default value          
    CRPIX4  =              1.00000 / [pixel] 4th pixel index of reference point       
    PC4_4   =              1.00000 / Default value, no rotation                       
    PC4_1   =       -10.0000000000 / Contribution of dimension 1 to coordinate 4      
                                                                                      
                                                                                      
               -----------------------------------------------------------------      
               | Auxiliary data and reference to bintab with variable keywords |      
               -----------------------------------------------------------------      
    VAR_KEYS= 'VARIABLE_KEYWORDS;TIMAQOBT,MIRRPOS,TN_FOCUS,TN_GRAT,TN_SW,TN_LW,T_F&'  
    CONTINUE  'OCUS,T_GRAT,T_SW,T_LW,VN_MCPSW,VN_MCPLW,VN_GAPSW,VN_GAPLW,V_MCPSW,V&'  
    CONTINUE  '_MCPLW,V_GAPSW,V_GAPLW,TIMAQUTC,CRDER1,CRDER2,RADCAL[O II 718 - Pea&'  
    CONTINUE  'k]                                                                &'   
    CONTINUE  '' / Variable keywords                                                  
    TIMAQOBT=        751767561.001 / [OBT] Average Start time of data acquisition     
    MIRRPOS =              37413.4 / [adu] Average Scan mirror position               
    TN_FOCUS=              1706.75 / [adu]     Average SFM focus   temperature        
    TN_GRAT =              1731.55 / [adu]     Average SFM grating temperature        
    TN_SW   =              2778.72 / [adu]     Average HAS SW      temperature        
    TN_LW   =              2779.41 / [adu]     Average HAS LW      temperature        
    T_FOCUS =              21.0948 / [Celsius] Average SFM focus   temperature        
    T_GRAT  =              20.3552 / [Celsius] Average SFM grating temperature        
    T_SW    =             -19.9996 / [Celsius] Average HAS SW      temperature        
    T_LW    =             -20.0175 / [Celsius] Average HAS LW      temperature        
    VN_MCPSW=                 2706 / [adu] Average MCP SW voltage                     
    VN_MCPLW=                 2580 / [adu] Average MCP LW voltage                     
    VN_GAPSW=                 2934 / [adu] Average GAP SW voltage                     
    VN_GAPLW=                 2936 / [adu] Average GAP LW voltage                     
    V_MCPSW =                  897 / [V]   Average MCP SW voltage                     
    V_MCPLW =                  846 / [V]   Average MCP LW voltage                     
    V_GAPSW =                 2792 / [V]   Average GAP SW voltage                     
    V_GAPLW =                 2794 / [V]   Average GAP LW voltage                     
    TIMAQUTC= '2023-10-28T00:22:41.233' / [UTC] Average Start t. of data acquisition  
                                                                                      
    RADCAL  =        54.6801261664 / [DN/(W m-2 sr-1 nm-1)] Average calibration fact  
                                                                                      
                                                                                      
               ----------------------------------------                               
               | Keywords describing processing steps |                               
               ----------------------------------------                               
    PRSTEP1 = 'COMPRESSION'        / Type of processing, step 1                       
    PRPROC1 = 'JPEG Compression (On-board)' / Name of procedure, step 1               
                                                                                      
    PRSTEP2 = 'TELEMETRY-PARSING'  / XML decoding, decompression if applicable, etc   
    PRPROC2 = 'spice_process_telemetry.pro' / Name of procedure, step 2               
    PRPVER2 = '03.07.00'           / Version of procedure, step 2                     
    PRLIB2A = 'uio-spice-pipeline/telemetry_parsing' / Library containing PRPROC2     
    PRVER2A = '4681    '           / UiO SVN revision number of PRLIB2A (2024-08-07)  
                                                                                      
    PRSTEP3 = 'PIXEL-LEVEL-OFFSET-SUBTRACTION' / Type of processing, step 3           
    PRPROC3 = 'spice_file_to_oslo_fits.pro' / Name of procedure, step 3               
    PRPVER3 = '4633    '           / UiO SVN revision number of PRPROC3 (2024-07-03)  
    PRPREF3 = 'pixel_level_offset = 200' / [adu] Offset subtracted from data values   
    PRLIB3A = 'uio-spice-pipeline' / Software library containing PRPROC3              
    PRVER3A = '4777    '           / UiO SVN revision number of PRLIB3 (2024-09-06)   
                                                                                      
    PRSTEP4 = 'SPATIAL-COORDINATE-CALCULATION' / Type of processing                   
    PRPROC4 = 'get_sunspice_hpc_point.pro' / Proc. returning s/c helioproj. coords    
    PRPVER4 =                60067 / Mod. julday of PRPROC4 (2023-05-03)              
    PRPARA4 = 'correction = "lt+s"' / Correct for velocity aberration                 
    COMMENT                                                                           
    COMMENT    ABERRATION CORRECTION APPLIED TO THE S/C COORDINATES                   
    COMMENT                                                                           
    PRREF4  = 'spk="solo_ANC_soc-orbit-stp_20200210-20301120_327_V1_00367_V01.bsp"&'  
    CONTINUE  ',spk_date = "2024-08-21"                                           &'  
    CONTINUE  ',ck="solo_ANC_soc-flown-att_20231027T164551-20231028T204439_V01.bc"&'  
    CONTINUE  ',ck_date  = "2023-10-29"                                           &'  
    CONTINUE  '' / Name and date of loaded ephemeris (spk) and attitude (ck) files    
    PRLIB4A = '$SSW/packages/sunspice/idl/' / Software library containing PRPROC4     
    PRVER4A =                60345 / Mod. julday of PRLIB4A (2024-02-05)              
                                                                                      
    PRSTEP5 = 'SPATIAL-COORDINATE-CORRECTION' / Type of processing, step 5            
    PRPROC5 = 'correct_spice_offset_relative_to_spacecraft.pro' / Name of procedure,  
    PRPVER5 = '3.0     '           / Version of procedure, step 5                     
    PRREF5  = 'delta_instrument_x = -79,                                          &'  
    CONTINUE  'delta_instrument_y = -45                                           &'  
    CONTINUE  '' / [arcsec] constant SPICE vs spacecraft offset                       
    PRLIB5A = 'uio-spice-pipeline' / Software library containing PRPROC5              
    PRVER5A = '4777    '           / UiO SVN revision number of PRLIB5A (2024-09-06)  
                                                                                      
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
    CONTINUE  '' / Additional info, step 6                                            
    PRLIB6A = 'uio-spice-pipeline/calibration                                     '   
    PRVER6A = '4763    '           / Version of software library (2024-09-03)         
                                                                                      
    PRSTEP7 = 'FLATFIELDING                                                       '   
    PRPROC7 = 'spice_prep_flat_field_correction.pro                               '   
    PRPVER7 = '1.6                                                                '   
    PRREF7  = 'flat = "ground-calibration flat field"                             '   
    PRLIB7A = 'uio-spice-pipeline/calibration                                     '   
    PRVER7A = '4763    '           / Version of software library (2024-09-03)         
                                                                                      
    PRSTEP8 = 'BURN-IN-CORRECTION                                                 '   
    PRPROC8 = 'spice_prep_burnin_correction.pro                                   '   
    PRPVER8 = '1.4                                                                '   
    PRREF8  = 'burn_in_correction_data_version = "2024-08-28",                    &'  
    CONTINUE  'burn_in_correction_defined_for_this_hdu = 0                        &'  
    CONTINUE  '' / Additional info, step 8                                            
    PRLIB8A = 'uio-spice-pipeline/calibration                                     '   
    PRVER8A = '4763    '           / Version of software library (2024-09-03)         
                                                                                      
    PRSTEP9 = 'SPATIAL-SPECTRAL-DISTORTION-CORRECTION                             '   
    PRPROC9 = 'spice_prep_distortion_correction.pro                               '   
    PRPVER9 = '4.0                                                                '   
    PRLIB9A = 'uio-spice-pipeline/calibration                                     '   
    PRVER9A = '4763    '           / Version of software library (2024-09-03)         
    PRREF9  = 'distortion_correction_matrix_version = "2024-07-04",               &'  
    CONTINUE  'lambda_vs_temperature_correction_version = "2024-04-18"            &'  
    CONTINUE  '' / Additional info, step 9                                            
                                                                                      
    PRSTEP10= 'RADIOMETRIC-CALIBRATION                                            '   
    PRPROC10= 'spice_prep_radiometric_calibration.pro                             '   
    PRPVER10= '3.0                                                                '   
    PRREF10 = 'method = "based on comparison to QS SUMER spectrum",               &'  
    CONTINUE  'response_file_version = "2024-08-28",                              &'  
    CONTINUE  'interpolated_sw_response = 0.39173999                              &'  
    CONTINUE  '' / Additional info, step 10                                           
    PRLIB10A= 'uio-spice-pipeline/calibration                                     '   
    PRVER10A= '4763    '           / Version of software library (2024-09-03)         
                                                                                      
                                                                                      
               -------------------------------------------------                      
               | Hardware and software processing environment  |                      
               -------------------------------------------------                      
    LONGSTRN= 'OGIP 1.0'           / The OGIP long string convention may be used.     
    COMMENT This FITS file may contain long string keyword values that are            
    COMMENT continued over multiple keywords.  This convention uses the  '&'          
    COMMENT character at the end of a string which is then continued                  
    COMMENT on subsequent keywords whose name = 'CONTINUE'.                           
    PRENV2  = '  Kernel: Linux                                                    &'  
    CONTINUE  '  Kernel release number: 5.14.0-362.24.1.el9_3.x86_64              &'  
    CONTINUE  '  Architecture: x86_64                                             &'  
    CONTINUE  '  Host name: astro-sdc-fs2.uio.no                                  &'  
    CONTINUE  '  OS: Red Hat Enterprise Linux 9.4 (Plow)                          &'  
    CONTINUE  '  CPU: Intel(R) Xeon(R) Silver 4214R CPU @ 2.40GHz                 &'  
    CONTINUE  '  IDL 8.9.0 (Jun 07 2023 (452795)), memory bits: 64, file offset bi&'  
    CONTINUE  'ts: 64      ' / Hardware and software                                  
                                                                                      
                                                                                      
               ----------------------------------------------                         
               | SOLARNET keywords, and additional keywords |                         
               ----------------------------------------------                         
    SOLARNET=              1.00000 / Fully/Partially/No SOLARNET compliant (1/0.5/-1  
    OBS_HDU =                    1 / HDU contains observational data (1) or not (0)   
    PARENT  = 'solo_L1_spice-n-ras_20231028T001206_V22_218104189-001.fits' / L1 file  
    FILE_RAW= 'sc_2023_10_27.xml;sc_2023_10_28.xml' / Telemetry file                  
    INFO_URL= 'https://spice.ias.u-psud.fr/' / URL to additional information          
                                                                                      
                                                                                      
               ----------------------------                                           
               | Solar Ephemeris Keywords |                                           
               ----------------------------                                           
    DSUN_OBS=        76364789406.2 / [m]  S/C distance from Sun                       
    DSUN_AU =       0.510467110940 / [AU] S/C distance from Sun                       
    RSUN_ARC=        1879.06555482 / [arcsec] Apparent photospheric Solar radius      
    RSUN_REF=          6.95700E+08 / [m]      Assumed  photospheric Solar radius      
    SOLAR_B0=        7.91285164850 / [deg] Tilt angle of Solar North toward S/C       
    SOLAR_P0=        26.0673040210 / [deg] S/C Celestial North to Solar North angle   
    SOLAR_EP=        2.82602553957 / [deg] S/C Ecliptic  North to Solar North angle   
    CAR_ROT =                 2277 / Carrington rotation number                       
    HGLT_OBS=        7.91285164850 / [deg] S/C Heliographic latitude (B0 angle)       
    HGLN_OBS=       -25.4712925367 / [deg] S/C Heliographic longitude                 
    CRLT_OBS=        7.91285164850 / [deg] S/C Carrington   latitude (B0 angle)       
    CRLN_OBS=        338.343653812 / [deg] S/C Carrington   longitude (L0 angle)      
    HEEX_OBS=        68927768471.6 / [m]   S/C Heliocentric Earth Ecliptic X          
    HEEY_OBS=       -32830674481.2 / [m]   S/C Heliocentric Earth Ecliptic Y          
    HEEZ_OBS=        1640307195.67 / [m]   S/C Heliocentric Earth Ecliptic Z          
    HCIX_OBS=        29536351331.6 / [m]   S/C Heliocentric Inertial X                
    HCIY_OBS=       -69632349934.5 / [m]   S/C Heliocentric Inertial Y                
    HCIZ_OBS=        10512889882.3 / [m]   S/C Heliocentric Inertial Z                
    HCIX_VOB=        44783.9572516 / [m/s] S/C Heliocentric Inertial X Velocity       
    HCIY_VOB=       -5607.86847139 / [m/s] S/C Heliocentric Inertial Y Velocity       
    HCIZ_VOB=        3933.67235432 / [m/s] S/C Heliocentric Inertial Z Velocity       
    HAEX_OBS=        16885.2531871 / [m]   S/C Heliocentric Aries Ecliptic X          
    HAEY_OBS=        41919.0798818 / [m]   S/C Heliocentric Aries Ecliptic Y          
    HAEZ_OBS=        3194.33260165 / [m]   S/C Heliocentric Aries Ecliptic Z          
    HEQX_OBS=        68285773007.3 / [m]   S/C Heliocentric Earth Equatorial X        
    HEQY_OBS=       -32528655246.9 / [m]   S/C Heliocentric Earth Equatorial Y        
    HEQZ_OBS=        10512889882.3 / [m]   S/C Heliocentric Earth Equatorial Z        
    GSEX_OBS=        79736212277.5 / [m]   S/C Geocentric   Solar Ecliptic X          
    GSEY_OBS=        32830674481.2 / [m]   S/C Geocentric   Solar Ecliptic Y          
    GSEZ_OBS=        1640307195.67 / [m]   S/C Geocentric   Solar Ecliptic Z          
    OBS_VR  =        22976.5305228 / [m/s] Radial velocity of S/C away from the Sun   
    EAR_TDEL=        241.164143438 / [s] Time(Sun to Earth)-Time(Sun to S/C)          
    SUN_TIME=        254.725518833 / [s] Time(Sun centre to S/C)                      
    DATE_EAR= '2023-10-28T00:16:07.397' / [UTC] DATE-BEG + EAR_TDEL                   
    DATE_SUN= '2023-10-28T00:07:51.507' / [UTC] DATE-BEG - SUN_TIME                   
                                                                                      
                                                                                      
               ----------------------------------------------------------------       
               | Keywords describing window placement on destretched detector |       
               ----------------------------------------------------------------       
    PXPOS2  =              513.500 / [pixel] Central pixel in Y dimension             
    PXPOS3  =              236.500 / [pixel] Central pixel in dispersion dimension    
                                                                                      
                                                                                      
               -------------------------                                              
               | HISTORY and checksums |                                              
               -------------------------                                              
    HISTORY process_request.pro                                                       
    HISTORY spice_process_telemetry.pro                                               
    HISTORY spice_l0_to_l1.pro                                                        
    HISTORY spice_prep.pro                                                            
    DATASUM = '269147679'          / data unit checksum created 2024-09-08T23:55:54   
    CHECKSUM= '5VEW7TBT5TBT5TBT'   / HDU checksum created 2024-09-08T23:55:54         
    END                                                                               
