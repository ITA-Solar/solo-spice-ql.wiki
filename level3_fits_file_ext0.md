# Level 3 FITS file

- [Level 3 FITS file](#level-3-fits-file)
  * [[[Extension 0 - Data (not used)|level3_fits_file]]](#--extension-0---data--not-used--level3-fits-file--)
  * [Extension 0 - Fit components and parameters](#extension-0---fit-components-and-parameters)
    + [Keywords](#keywords)
    + [Keywords valid for this HDU](#keywords-valid-for-this-hdu)
    + [Keywords describing each component](#keywords-describing-each-component)
    + [Keywords describing each parameter in a component](#keywords-describing-each-parameter-in-a-component)
    + [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
    + [Study parameters valid for all Obs-HDUs in this file](#study-parameters-valid-for-all-obs-hdus-in-this-file)
    + [Other keywords valid for all Obs-HDUs in this file](#other-keywords-valid-for-all-obs-hdus-in-this-file)
    + [STUDYFLG and its derived keywords](#studyflg-and-its-derived-keywords)
    + [Keywords valid for this HDU (WINDOW0_77.05)](#keywords-valid-for-this-hdu--window0-7705-)
    + [Auxiliary data and reference to bintab with variable keywords](#auxiliary-data-and-reference-to-bintab-with-variable-keywords)
    + [Keywords describing processing steps](#keywords-describing-processing-steps)
    + [Hardware and software processing environment](#hardware-and-software-processing-environment)
    + [SOLARNET keywords, and additional keywords](#solarnet-keywords--and-additional-keywords)
    + [Solar Ephemeris Keywords](#solar-ephemeris-keywords)
    + [Keywords describing window placement on destretched detector](#keywords-describing-window-placement-on-destretched-detector)
    + [HISTORY and checksums](#history-and-checksums)
  * [[[Extension 2 - xxx|level3_fits_file_ext2]]](#--extension-2---xxx-level3-fits-file-ext2--)
  * [[[Extension 3 - xxx|level3_fits_file_ext3]]](#--extension-3---xxx-level3-fits-file-ext3--)


## [[Extension 0 - Data (not used)|level3_fits_file]]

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
            
                                                                    
### Keywords describing the whole ANA:

All elements of ANA:
- Filename (string)
- Datasource (string)
- Definition (string)
- Missing (number)
- Label (string)
- History (string array)

ANAFILE = ANA filename  
ANADSRC = Datasource of ANA  
ANADEF = Definition of ANA  
ANAMISS = Missing value in used data  
ANALABEL = Label of ANA  
ANAHISTO = History of ANA  
CMPCNTnn = Number of fit components

All datacubes belonging to the ANA:
- Lambda (lambda , X , Y , time) (TO BE ADDED?)
- Data (lambda , X , Y , time) (TO BE ADDED?)
- Weights (lambda , X , Y , time)
- Fit (struct, number of fit components) (as keywords in this extension)
- Result (fit parameters + Chi^2 , X , Y , time) (in this extension)
- Residual (lambda , X , Y , time)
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

All elements of a component in ANA:
- Name (string)
- Func_name ('comp_poly', 'comp_gauss', 'comp_bgauss', 'comp_voig')
- Func_string ('p0', 'g', 'b', 'v')
- Multiplicative (0, 1)
- Include (0, 1)
- Description (string array)
- Param (struct array)

CMPTYPnn = Type of Fit component nn ('Polynomial', 'Gauss', 'Broadened gauss', 'Voigt gauss', 'Chi-squared')  
CMPNAMnn = Name of component nn  
CMPDESnn = Description of component nn  
CMPMULnn = Indicates whether component nn is multiplicative  
CMPINCnn = Indicates whether component nn is included in fit  
PARCNTnn = Number of parameters for component nn ((n+1) for polynomials of order n, 3 for Gauss, 5 for broadened gauss, 4 for Voigt gauss, 1 for Chi-squared)  


### Keywords describing each parameter in a component

All elements of a parameter in a component in ANA:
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
PRDESnna = Description of parameter a (letter) for component nn  
PRINInna = Initial value of parameter a (letter) for component nn  
PRVALnna = Value of parameter a (letter) for component nn  
PRMAXnna = Maximum value of parameter a (letter) for component nn  
PRMINnna = Minimum value of parameter a (letter) for component nn  
PRTRAnna = Linear coefficient of parameter a (letter) for component nn in (Lambda = PRVAL * PRTRA + PRTRB)  
PRTRBnna = Linear offset of parameter a (letter) for component nn in (Lambda = PRVAL * PRTRA + PRTRB)  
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


### Study parameters valid for all Obs-HDUs in this file

STUDYTYP= 'Raster  '           / Sit-and-stare, Raster or Single Exposure       
STUDYDES= 'Combined Co-alignment study for LTP03' / Study description           
STUDY   = 'CAL_CP_COALIGN_SC_SL04_9.7S_FF' / SPICE Study name                   
OBS_MODE= 'CAL_CP_COALIGN_SC_SL04_9.7S_FF' / = STUDY                            
OBS_TYPE= '7KZY    '           / Unique code for OBS_MODE                       
AUTHOR  = 'Tim Grundy'         / Author of study                                
STP     =                  140 / SoLO Short-Term Plan number                    
OBS_ID  = 'SSPI_031A_000_000_7KZY_114' / SOC Observation ID                     
SPIOBSID=             50331869 / SPICE Observation ID (hex 30000dd)             
OBS_DESC= 'Cross Cal placeholder part 2' / Observation description              
PURPOSE = 'Calibration'        / Purpose of study (Science/Calibration/Checkout)
READMODE= 'Destructive'        / Destructive or non-destructive                 
TRIGGERD= 'None    '           / Event that triggered observation               
TARGET  = 'None    '           / Planned type of target                         
SOOPNAME= 'None    '           / SOOP Campaign name(s)                          
SOOPTYPE= '000     '           / SOOP Campaign name code(s)                     
APID    =                 1404 / Application Process ID                         
NRASTERS=                    2 / Number of planned rasters for this SPIOBSID    
RASTERNO=                    1 / Raster number (starting at 0)                  
STUDY_ID=                   21 / On-board Study ID slot (0-63)                  
MISOSTUD=                 1920 / Ground study ID used in MISO planning tool     
XSTART  =                  320 / [arcsec] Slit instr. x rel. to instr. boresight
XPOSURE =              9.70000 / [s] Total effective exposure time              
FOCUSPOS=                11801 / Focus position                                 
NSEGMENT=                    5 / Number of segments per window                  
NWIN    =                    4 / Total number of windows (incl. db and int win) 
NWIN_PRF=                    4 / Number of windows not dumbbell or Intensity    
NWIN_DUM=                    0 / Number of dumbbell windows                     
NWIN_INT=                    0 / Number of Intensity-windows                    
                                                                                
                                                                                
### Other keywords valid for all Obs-HDUs in this file

TIMESYS = 'UTC     '           / TIMESYS included for readability               
DATEREF = '2021-03-22T11:27:21.900' / [UTC] Zero point of time coordinate       
DATE-BEG= '2021-03-22T11:27:21.900' / [UTC] Beginning of data acquisition       
DATE-OBS= '2021-03-22T11:27:21.900' / [UTC] Equals DATE-BEG                     
DATE-AVG= '2021-03-22T11:40:41.899' / [UTC] Data acquisition midpoint           
DATE-END= '2021-03-22T11:54:01.603' / [UTC] End of data acquisition             
SEQ_BEG = '2021-03-22T11:00:02' / [UTC] Approximated start of observation series
TELAPSE =        1599.70300007 / [s] Elapsed time between beg. and end of acqu. 
OBT_BEG =        669727583.701 / Start acquisition time in OBT                  
LEVEL   = 'L2      '           / Data processing level                          
CREATOR = 'SDP-SPICE'          / Name of pipeline                               
ORIGIN  = 'University of Oslo' / Name of institution                            
VERS_SW = '2892    '           / UiO SVN revision number of L2 pipeline         
VERS_CAL= '2878    '           / UiO SVN revision number of calibration software
VERSION = '05      '           / Incremental file version number                
COMPLETE= 'C       '           / Complete data set                              
OBSRVTRY= 'Solar Orbiter'      / Observatory Name                               
INSTRUME= 'SPICE   '           / Instrument name                                
CROTA   =       -1.36916094021 / [deg] S/C counter-clockwise roll rel to Solar N
                                                                                
                                                                                
### STUDYFLG and its derived keywords

STUDYFLG=                    0 / Study flags                                    
NOSPECTR=                    0 / Applies only to dumbbells                      
CALMODE =                    0 / Applies only to full frame readouts            
DBLEXP  =                    0 / If set, double exposure is enabled             
DBLEXPNO=                    0 / Applies only when DBLEXP=1                     
DARKMAP =                    0 / If set, a dark map was subtracted on-board     
BLACKLEV=                    0 / If set, a bias frame was subtracted on-board   
                                                                                
                                                                                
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
                                                                                
                                                                                
### Auxiliary data and reference to bintab with variable keywords

VAR_KEYS= 'VARIABLE_KEYWORDS;TIMAQOBT,MIRRPOS,TN_FOCUS,TN_GRAT,TN_SW,TN_LW,T_F&'
CONTINUE  'OCUS,T_GRAT,T_SW,T_LW,VN_MCPSW,VN_MCPLW,VN_GAPSW,VN_GAPLW,V_MCPSW,V&'
CONTINUE  '_MCPLW,V_GAPSW,V_GAPLW,TIMAQUTC                                   &' 
CONTINUE  '' / Variable keywords                                                
TIMAQOBT=        669728378.701 / [OBT] Average Start time of data acquisition   
MIRRPOS =              39725.5 / [adu] Average Scan mirror position             
TN_FOCUS=              2099.43 / [adu]     Average SFM focus   temperature      
TN_GRAT =              2271.27 / [adu]     Average SFM grating temperature      
TN_SW   =              2791.66 / [adu]     Average HAS SW      temperature      
TN_LW   =              2790.14 / [adu]     Average HAS LW      temperature      
T_FOCUS =              10.1506 / [Celsius] Average SFM focus   temperature      
T_GRAT  =              5.66319 / [Celsius] Average SFM grating temperature      
T_SW    =             -20.3387 / [Celsius] Average HAS SW      temperature      
T_LW    =             -20.2988 / [Celsius] Average HAS LW      temperature      
VN_MCPSW=                 2705 / [adu] Average MCP SW voltage                   
VN_MCPLW=                 2587 / [adu] Average MCP LW voltage                   
VN_GAPSW=                 2934 / [adu] Average GAP SW voltage                   
VN_GAPLW=                 2937 / [adu] Average GAP LW voltage                   
V_MCPSW =                  897 / [V]   Average MCP SW voltage                   
V_MCPLW =                  849 / [V]   Average MCP LW voltage                   
V_GAPSW =                 2792 / [V]   Average GAP SW voltage                   
V_GAPLW =                 2795 / [V]   Average GAP LW voltage                   
TIMAQUTC= '2021-03-22T11:40:36.901' / [UTC] Average Start t. of data acquisition
                                                                                
                                                                                
### Keywords describing processing steps

PRSTEP1 = 'COMPRESSION'        / Type of processing, step 1                     
PRPROC1 = 'JPEG Compression (On-board)' / Name of procedure, step 1             
                                                                                
PRSTEP2 = 'TELEMETRY-PARSING'  / XML decoding, decompression if applicable, etc 
PRPROC2 = 'spice_process_telemetry.pro' / Name of procedure, step 2             
PRPVER2 = '02.01.01'           / Version of procedure, step 2                   
PRLIB2A = 'uio_spice_pipeline' / Software library containing PRPROC2            
                                                                                
PRSTEP3 = 'DARK-SUBTRACTION'   / Type of processing, step 3                     
PRPROC3 = 'spice_prep_dark_offset_correction.pro' / Name of procedure, step 3   
PRPVER3 = '1.2     '           / Version of procedure, step 3                   
PRPARA3 = 'dark_spiobsid=50331787' / Parameters for PRPROC3                     
PRLIB3A = 'uio-spice-pipeline' / Software library containing PRPROC3            
                                                                                
PRSTEP4 = 'FLATFIELDING'       / Type of processing, step 4                     
PRPROC4 = 'spice_prep_flat_field_correction.pro' / Name of procedure, step 4    
PRPVER4 = '1.2     '           / Version of procedure, step 4                   
PRPARA4 = 'ground-calibration flat field' / Parameters for PRPROC4              
PRLIB4A = 'uio-spice-pipeline' / Software library containing PRPROC4            
                                                                                
PRSTEP5 = 'SPATIAL-SPECTRAL-DISTORTION-CORRECTION' / Type of processing, step 5 
PRPROC5 = 'spice_prep_distortion_correction.pro' / Name of procedure, step 5    
PRPVER5 = '2.1     '           / Version of procedure, step 5                   
PRPARA5 = 'distortion correction matrix version: 2021-04-12' / Parameters for PR
PRLIB5A = 'uio-spice-pipeline' / Software library containing PRPROC5            
                                                                                
PRSTEP6 = 'RADIOMETRIC-CALIBRATION' / Type of processing, step 6                
PRPROC6 = 'spice_prep_radiometric_calibration.pro' / Name of procedure, step 6  
PRPVER6 = '1.2     '           / Version of procedure, step 6                   
PRPARA6 = 'based on comparison to QS SUMER spectrum' / Parameters for PRPROC6   
PRLIB6A = 'uio-spice-pipeline' / Software library containing PRPROC6            
                                                                                
                                                                                
### Hardware and software processing environment

LONGSTRN= 'OGIP 1.0'           / The OGIP long string convention may be used.   
COMMENT This FITS file may contain long string keyword values that are          
COMMENT continued over multiple keywords.  This convention uses the  '&'        
COMMENT character at the end of a string which is then continued                
COMMENT on subsequent keywords whose name = 'CONTINUE'.                         
PRENV2  = '  Kernel: Linux                                                    &'  
CONTINUE  '  Kernel release number: 3.10.0-1062.4.3.el7.x86_64                &'  
CONTINUE  '  Architecture: x86_64                                             &'  
CONTINUE  '  Host name: astro-sdc-fs.uio.no                                   &'  
CONTINUE  '  OS: Red Hat Enterprise Linux Server release 7.9 (Maipo)          &'  
CONTINUE  '  CPU: Intel(R) Xeon(R) CPU E5-2630L v4 @ 1.80GHz                  &'  
CONTINUE  '  IDL 8.5 (Jul  7 2015), memory bits: 64, file offset bits: 64     &'  
CONTINUE  '' / Hardware and software                                            
                                                                                
                                                                                
### SOLARNET keywords, and additional keywords

SOLARNET=             0.500000 / Fully/Partially/No SOLARNET compliant (1/0.5/-1
OBS_HDU =                    1 / HDU contains observational data (1) or not (0) 
PARENT  = 'solo_L1_spice-n-ras_20210322T112721_V04_50331869-001.fits' / L1 file 
FILE_RAW= 'sc_2021_03_21.xml;sc_2021_03_22.xml' / Telemetry file                
INFO_URL= 'https://spice.ias.u-psud.fr/' / URL to additional information        
MIRRDELT=              156.907 / Slope of linear fit to MIRRPOS                 
SMIRRDEL=              2.07155 / Sigma of slope of linear fit to MIRRPOS        
                                                                                
                                                                                
### Solar Ephemeris Keywords

DSUN_OBS=        103546373445. / [m]  S/C distance from Sun                     
DSUN_AU =       0.692164785786 / [AU] S/C distance from Sun                     
RSUN_ARC=        1385.81633678 / [arcsec] Apparent photospheric Solar radius    
RSUN_REF=          6.95700E+08 / [m]      Assumed  photospheric Solar radius    
SOLAR_B0=        1.45284356387 / [deg] Tilt angle of Solar North toward S/C     
SOLAR_P0=        14.1538982579 / [deg] S/C Celestial North to Solar North angle 
SOLAR_EP=        7.25035533910 / [deg] S/C Ecliptic  North to Solar North angle 
CAR_ROT =                 2242 / Carrington rotation number                     
HGLT_OBS=        1.45284356387 / [deg] S/C Heliographic latitude (B0 angle)     
HGLN_OBS=       -107.800595260 / [deg] S/C Heliographic longitude               
CRLT_OBS=        1.45284356387 / [deg] S/C Carrington   latitude (B0 angle)     
CRLN_OBS=        192.159938375 / [deg] S/C Carrington   longitude (L0 angle)    
HEEX_OBS=       -31729244976.7 / [m]   S/C Heliocentric Earth Ecliptic X        
HEEY_OBS=       -98539990236.6 / [m]   S/C Heliocentric Earth Ecliptic Y        
HEEZ_OBS=        2230872264.65 / [m]   S/C Heliocentric Earth Ecliptic Z        
HCIX_OBS=        103469696019. / [m]   S/C Heliocentric Inertial X              
HCIY_OBS=       -2996845096.39 / [m]   S/C Heliocentric Inertial Y              
HCIZ_OBS=        2625334063.15 / [m]   S/C Heliocentric Inertial Z              
HCIX_VOB=        12486.0032783 / [m/s] S/C Heliocentric Inertial X Velocity     
HCIY_VOB=        34361.4223567 / [m/s] S/C Heliocentric Inertial Y Velocity     
HCIZ_VOB=       -538.559612978 / [m/s] S/C Heliocentric Inertial Z Velocity     
HAEX_OBS=       -30035.8382612 / [m]   S/C Heliocentric Aries Ecliptic X        
HAEY_OBS=        20500.7836002 / [m]   S/C Heliocentric Aries Ecliptic Y        
HAEZ_OBS=        3803.15164450 / [m]   S/C Heliocentric Aries Ecliptic Z        
HEQX_OBS=       -31644488483.1 / [m]   S/C Heliocentric Earth Equatorial X      
HEQY_OBS=       -98557523423.5 / [m]   S/C Heliocentric Earth Equatorial Y      
HEQZ_OBS=        2625334063.15 / [m]   S/C Heliocentric Earth Equatorial Z      
GSEX_OBS=        180800306798. / [m]   S/C Geocentric   Solar Ecliptic X        
GSEY_OBS=        98539990236.6 / [m]   S/C Geocentric   Solar Ecliptic Y        
GSEZ_OBS=        2230872264.65 / [m]   S/C Geocentric   Solar Ecliptic Z        
OBS_VR  =        11468.6125016 / [m/s] Radial velocity of S/C away from the Sun 
EAR_TDEL=        151.854014873 / [s] Time(Sun to Earth)-Time(Sun to S/C)        
SUN_TIME=        345.393523693 / [s] Time(Sun centre to S/C)                    
DATE_EAR= '2021-03-22T11:29:53.754' / [UTC] DATE-BEG + EAR_TDEL                 
DATE_SUN= '2021-03-22T11:21:36.506' / [UTC] DATE-BEG - SUN_TIME                 
                                                                                
                                                                                
### Keywords describing window placement on destretched detector

PXPOS2  =              513.500 / [pixel] Central pixel in Y dimension           
PXPOS3  =              772.500 / [pixel] Central pixel in dispersion dimension  
                                                                                
                                                                                
### HISTORY and checksums

HISTORY process_request.pro                                                     
HISTORY spice_process_telemetry.pro                                             
HISTORY spice_l0_to_l1.pro                                                      
HISTORY spice_prep.pro                                                          
DATASUM = '1785367385'         / data unit checksum created 2021-06-01T17:05:14 
CHECKSUM= 'PaBjRT9hPYAhPY7h'   / HDU checksum created 2021-06-01T17:05:14       



## [[Extension 2 - xxx|level3_fits_file_ext2]]
## [[Extension 3 - xxx|level3_fits_file_ext3]]
