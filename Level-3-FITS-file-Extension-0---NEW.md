SIMPLE  =                    T / Written by IDL:  Tue Jun 27 14:46:20 2023      
BITPIX  =                  -64 / Number of bits per data pixel                  
NAXIS   =                    3 / Number of data axes                            
NAXIS1  =                    8 /                                                
NAXIS2  =                   64 /                                                
NAXIS3  =                  830 /                                                
EXTEND  =                    T / FITS data may contain extensions               
DATE    = '2023-06-27T14:46:20.000' /  Date and time of FITS file creation      
                                                                                
EXTNAME = 'V02_184549660-000 ext00 results' /  Extension name                   
FILENAME= 'solo_L3_spice-n-ras_20230404T040302_V47_184549660-000.fits' /  Filena  
PGEXTNAM= 'O III 703 / Mg IX 706 (Merged)' /  Extension name in progenitor file  
PGFILENA= 'solo_L2_spice-n-ras_20230404T040302_V02_184549660-000.fits' /  Progen  
                                                                                
                                                                                
           -------------------------------------                                
           | Keywords describing the whole ANA |                                
           -------------------------------------                                
ANA_NCMP=                    3 /  Number of fit components                      
RESEXT  = 'V02_184549660-000 ext00 results' /  Extension name of results        
DATAEXT = 'V02_184549660-000 ext00 data' /  Extension name of data              
RESIDEXT= 'V02_184549660-000 ext00 residuals' /  Extension name of residuals    
WGTEXT  = 'V02_184549660-000 ext00 weights' /  Extension name of weights        
INCLEXT = 'V02_184549660-000 ext00 includes' /  Extension name of includes      
CONSTEXT= 'V02_184549660-000 ext00 constants' /  Extension name of constants    
                                                                                
NXDIM   =                    1 /  Number of dimensions absorbed by analysis     
XDIMTY1 = 'WAVE    '           /  Type of 1st dim absorbed by analysis          
XDIMXT1 = 'V02_184549660-000 ext00 lambda' /  Extension name of 1st dim absorbed  
                                                                                
                                                                                
           ---------------------------------------                              
           | Keywords describing fit component 1 |                              
           ---------------------------------------                              
CMPTYP1 = 'Gaussian'           /  Type of fit component 1                       
CMPNAM1 = 'AutoGauss 70.31'    /  Name of fit component 1                       
CMPSTR1 = 'g       '           /  Function string of fit component 1            
LONGSTRN= 'OGIP 1.0'           / The OGIP long string convention may be used.   
COMMENT This FITS file may contain long string keyword values that are          
COMMENT continued over multiple keywords.  This convention uses the  '&'        
COMMENT character at the end of a string which is then continued                
COMMENT on subsequent keywords whose name = 'CONTINUE'.                         
CMPDES1 = 'This component is a single Gaussian, with three parameters,;intensi&'  
CONTINUE  'ty, position, and width.;The line position is described as a veloci&'  
CONTINUE  'ty shift in km/s ;relative to the "lab wavelength" (~70.3084).;NOTE&'  
CONTINUE  ': Having a positive linear transformation A coefficient;means that &'  
CONTINUE  'redshifts correspond to a positive velocity, and;a negative A works&'  
CONTINUE  ' the other way around.' /  Description of fit component 1            
CMPMUL1 =                    0 /  Indicates whether component is multiplicative  
CMPINC1 =                    1 /  Indicates whether component is included in fit  
CMP_NP1 =                    3 /  Number of parameters in fit component 1       
PNAME1A = 'intensity'          /  Name of parameter a for component 1           
PUNIT1A = 'W/m2/sr/nm'         /  Phys. unit of parameter a for component 1     
PDESC1A = 'This parameter describes the amplitude of the Gaussian, in the same&'  
CONTINUE  ';units as the data being fitted&' / Description of parameter a for   
CONTINUE  '' / component 1                                                      
PINIT1A =            0.0519384 /  Initial value of parameter a for component 1   
PMAX1A  =              51.9384 /  Maximum value of parameter a for component 1   
PMIN1A  =              0.00000 /  Minimum value of parameter a for component 1   
PTRA1A  =              1.00000 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB1A  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS1A =                    0 /  1 if parameter a for component 1 is constant   
PNAME1B = 'velocity'           /  Name of parameter b for component 1           
PUNIT1B = 'km/s    '           /  Phys. unit of parameter b for component 1     
PDESC1B = 'The line position is described as a velocity shift in km/s ;relativ&'  
CONTINUE  'e to the "lab wavelength" (~70.3084).;NOTE: Having a positive linea&'  
CONTINUE  'r transformation A coefficient;means that redshifts correspond to a&'  
CONTINUE  ' positive velocity, and;a negative A works the other way around.&' /   
CONTINUE  '' /  Description of parameter b for component 1                      
PINIT1B =              0.00000 /  Initial value of parameter b for component 1  
PMAX1B  =              150.009 /  Maximum value of parameter b for component 1  
PMIN1B  =             -150.009 /  Minimum value of parameter b for component 1  
PTRA1B  =          0.000234361 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB1B  =              70.3084 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS1B =                    0 /  1 if parameter b for component 1 is constant   
PNAME1C = 'width   '           /  Name of parameter c for component 1           
PUNIT1C = 'km/s    '           /  Phys. unit of parameter c for component 1     
PDESC1C = 'The width of the Gaussian.;Described as the FWHM, when a = 0.5/sqrt&'  
CONTINUE  '(2*alog(2)) = 0.4246609,;(default), or simply as the w in exp( - (d&'  
CONTINUE  'eltax/w)^2 * 0.5 ) ;when a = 1&' / Description of parameter c for    
CONTINUE  '' / component 1                                                      
PINIT1C =            0.0779877 /  Initial value of parameter c for component 1   
PMAX1C  =             0.117988 /  Maximum value of parameter c for component 1   
PMIN1C  =            0.0380316 /  Minimum value of parameter c for component 1   
PTRA1C  =             0.424661 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB1C  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS1C =                    0 /  1 if parameter c for component 1 is constant   
                                                                                
                                                                                
           ---------------------------------------                              
           | Keywords describing fit component 2 |                              
           ---------------------------------------                              
CMPTYP2 = 'Gaussian'           /  Type of fit component 2                       
CMPNAM2 = 'AutoGauss 70.20'    /  Name of fit component 2                       
CMPSTR2 = 'g       '           /  Function string of fit component 2            
CMPDES2 = 'This component is a single Gaussian, with three parameters,;intensi&'  
CONTINUE  'ty, position, and width.;The line position is described as a veloci&'  
CONTINUE  'ty shift in km/s ;relative to the "lab wavelength" (~70.2002).;NOTE&'  
CONTINUE  ': Having a positive linear transformation A coefficient;means that &'  
CONTINUE  'redshifts correspond to a positive velocity, and;a negative A works&'  
CONTINUE  ' the other way around.' /  Description of fit component 2            
CMPMUL2 =                    0 /  Indicates whether component is multiplicative  
CMPINC2 =                    1 /  Indicates whether component is included in fit  
CMP_NP2 =                    3 /  Number of parameters in fit component 2       
PNAME2A = 'intensity'          /  Name of parameter a for component 2           
PUNIT2A = 'W/m2/sr/nm'         /  Phys. unit of parameter a for component 2     
PDESC2A = 'This parameter describes the amplitude of the Gaussian, in the same&'  
CONTINUE  ';units as the data being fitted&' / Description of parameter a for   
CONTINUE  '' / component 2                                                      
PINIT2A =            0.0408232 /  Initial value of parameter a for component 2  
PMAX2A  =              40.8232 /  Maximum value of parameter a for component 2  
PMIN2A  =              0.00000 /  Minimum value of parameter a for component 2  
PTRA2A  =              1.00000 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB2A  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS2A =                    0 /  1 if parameter a for component 2 is constant   
PNAME2B = 'velocity'           /  Name of parameter b for component 2           
PUNIT2B = 'km/s    '           /  Phys. unit of parameter b for component 2     
PDESC2B = 'The line position is described as a velocity shift in km/s ;relativ&'  
CONTINUE  'e to the "lab wavelength" (~70.2002).;NOTE: Having a positive linea&'  
CONTINUE  'r transformation A coefficient;means that redshifts correspond to a&'  
CONTINUE  ' positive velocity, and;a negative A works the other way around.&' /   
CONTINUE  '' /  Description of parameter b for component 2                      
PINIT2B =              0.00000 /  Initial value of parameter b for component 2  
PMAX2B  =              150.012 /  Maximum value of parameter b for component 2  
PMIN2B  =             -150.012 /  Minimum value of parameter b for component 2  
PTRA2B  =          0.000234001 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB2B  =              70.2002 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS2B =                    0 /  1 if parameter b for component 2 is constant   
PNAME2C = 'width   '           /  Name of parameter c for component 2           
PUNIT2C = 'km/s    '           /  Phys. unit of parameter c for component 2     
PDESC2C = 'The width of the Gaussian.;Described as the FWHM, when a = 0.5/sqrt&'  
CONTINUE  '(2*alog(2)) = 0.4246609,;(default), or simply as the w in exp( - (d&'  
CONTINUE  'eltax/w)^2 * 0.5 ) ;when a = 1&' / Description of parameter c for    
CONTINUE  '' / component 2                                                      
PINIT2C =            0.0479584 /  Initial value of parameter c for component 2  
PMAX2C  =            0.0879584 /  Maximum value of parameter c for component 2  
PMIN2C  =            0.0380316 /  Minimum value of parameter c for component 2  
PTRA2C  =             0.424661 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB2C  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS2C =                    0 /  1 if parameter c for component 2 is constant  
                                                                                
                                                                                
           ---------------------------------------                              
           | Keywords describing fit component 3 |                              
           ---------------------------------------                              
CMPTYP3 = 'Polynomial'         /  Type of fit component 3                       
CMPNAM3 = 'Background'         /  Name of fit component 3                       
CMPSTR3 = 'p0      '           /  Function string of fit component 3            
CMPDES3 = 'This component is a polynomial of degree 0' /  Description of fit com  
CMPMUL3 =                    0 /  Indicates whether component is multiplicative  
CMPINC3 =                    1 /  Indicates whether component is included in fit  
CMP_NP3 =                    1 /  Number of parameters in fit component 3       
PNAME3A = 'c0      '           /  Name of parameter a for component 3           
PUNIT3A = 'WAVE    '           /  Phys. unit of parameter a for component 3     
PDESC3A = 'This is the coefficient for x^0' /  Description of parameter a for co  
PINIT3A =           0.00384351 /  Initial value of parameter a for component 3  
PMAX3A  =              30000.0 /  Maximum value of parameter a for component 3  
PMIN3A  =              0.00000 /  Minimum value of parameter a for component 3  
PTRA3A  =              1.00000 /  Linear coefficient A in Lambda=PVAL*PTRA+PTRB  
PTRB3A  =              0.00000 /  Linear coefficient B in Lambda=PVAL*PTRA+PTRB  
PCONS3A =                    0 /  1 if parameter a for component 3 is constant   
                                                                                
                                                                                
           ---------------------------------------                              
           | Keywords describing fit component 4 |                              
           ---------------------------------------                              
CMPTYP4 = 'Polynomial'         /  Type of component 4                           
CMPNAM4 = 'Error of fit curve (Chi^2)' /  Name of component 4                   
CMP_NP4 =                    1 /  Number of parameters in component 4           
PNAME4A = 'Chi^2   '           /  Name of parameter a for component 4           
COMMENT FITS (Flexible Image Transport System) format is defined in 'Astronomy   
COMMENT and Astrophysics', volume 376, page 359; bibcode 2001A&A...376..359H    
                                                                                
                                                                                
           --------------------------------------------------------             
           | Study parameters valid for all Obs-HDUs in the L2 file |           
           --------------------------------------------------------             
STUDYTYP= 'Raster  '           / Sit-and-stare, Raster or Single Exposure       
STUDYDES= 'Context raster QS. Same lines as WAVES 2200' / Study description     
STUDY   = 'SCI_CONTEXT_QS_SC_SL04_20.0S_FF' / SPICE Study name                  
OBS_MODE= 'SCI_CONTEXT_QS_SC_SL04_20.0S_FF' / = STUDY                           
OBS_TYPE= 'KKte    '           / Unique code for OBS_MODE                       
AUTHOR  = 'Susanna Parenti'    / Author of study                                
OBS_ID  = 'SSPI_1100_RB1_111_KKte_11K' / SOC Observation ID                     
SPIOBSID=            184549660 / SPICE Observation ID (hex b00011c)             
OBS_DESC= 'Context raster for the high cadence in QS. 20s exposure time.  MISO&'  
CONTINUE  ' ID 2228' / Observation description                                  
PURPOSE = 'Science '           / Purpose of study (Science/Calibration/Checkout)  
READMODE= 'Destructive'        / Destructive or non-destructive                 
TRIGGERD= 'none    '           / Event that triggered observation               
TARGET  = 'none    '           / Planned type of target                         
SOOPNAME= 'R_BOTH_HRES_HCAD_Nanoflares' / SOOP Campaign name(s)                 
SOOPTYPE= 'RB1     '           / SOOP Campaign name code(s)                     
STP     =                  251 / SoLO Short-Term Plan number                    
SETFILE = 'flt14-study-set.xml' / Study Set (study definitions) filename        
SETVER  =                   23 / Study Set version                              
APID    =                 1404 / Application Process ID                         
NRASTERS=                    1 / Number of planned rasters for this SPIOBSID    
RASTERNO=                    0 / Raster number (starting at 0)                  
STUDY_ID=                    1 / On-board Study ID slot (0-63)                  
MISOSTUD=                 2228 / Ground study ID used in MISO planning tool     
XSTART  =                  126 / [arcsec] Slit instr. x rel. to instr. boresight  
XPOSURE =              20.0000 / [s] Total effective exposure time              
FOCUSPOS=                12293 / Focus position                                 
NWIN    =                    5 /  Number of windows                             
L2NWIN  =                    5 /  Total no of windows (incl. db and int win) in   
NWIN_PRF=                    5 / Number of windows not Dumbbell or Intensity    
NWIN_DUM=                    0 / Number of Dumbbell windows                     
NWIN_INT=                    0 / Number of Intensity-windows                    
NWIN_ORG=                    8 / Number of windows before merging adjacent win.  
                                                                                
PXCOV3  = '42-105, 691-722, 748-779, 1075-1170, 1791-1822' / [pixel] All PXBEG3-  
WAVECOV = '69.971603-70.751739, 76.193187-76.680772, 76.729531-77.217116, 96.9&'  
CONTINUE  '95983-97.881299, 102.97187-103.29905&' / [nm] All WAVEMIN-WAVEMAX,    
CONTINUE  '' / after merging adjacent windows                                   
                                                                                
                                                                                
           ------------------------------------------------------               
           | Other keywords valid for all Obs-HDUs in the L2 file |             
           ------------------------------------------------------               
TIMESYS = 'UTC     '           / TIMESYS included for readability               
DATEREF = '2023-04-04T04:03:02.346' / [UTC] Zero point of time coordinate       
DATE-BEG= '2023-04-04T04:03:02.346' / [UTC] Beginning of data acquisition       
DATE-OBS= '2023-04-04T04:03:02.346' / [UTC] Equals DATE-BEG                     
DATE-AVG= '2023-04-04T04:13:50.343' / [UTC] Data acquisition midpoint           
DATE-END= '2023-04-04T04:24:38.099' / [UTC] End of data acquisition             
SEQ_BEG = '2023-04-04T04:03:02' / [UTC] Approximated start of observation series  
TELAPSE =        1295.75300002 / [s] Elapsed time between beg. and end of acqu.  
OBT_BEG =        733896013.951 / Start acquisition time in OBT                  
LEVEL   = 'L3      '           /  Data processing level                         
CREATOR = 'SDP-SPICE'          / Name of pipeline                               
ORIGIN  = 'University of Oslo' / Name of institution                            
VERS_SW = '        '           / UiO SVN revision number of L2 pipeline         
VERS_CAL= '        '           / UiO SVN revision number of calibration software  
VERSION = '47      '           /  Incremental file version number               
OBSRVTRY= 'Solar Orbiter'      / Observatory Name                               
INSTRUME= 'SPICE   '           / Instrument name                                
CROTA   =        3.12826079952 / [deg] S/C counter-clockwise roll rel to Solar N  
                                                                                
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
                                                                                
                                                                                
           ----------------------------------------------------------------     
           | Keywords valid for  L2  HDU (O III 703 / Mg IX 706 (Merged)) |     
           ----------------------------------------------------------------     
WIN_TYPE= 'Narrow-slit Spectral' / Description of window type                   
DATAPROD= 'Narrow-slit Spectral Raster' / WIN_TYPE+STUDYTYP                     
TELESCOP= 'SOLO/SPICE/SW'      / Telescope/Sensor name/Detector array name      
DETECTOR= 'SW      '           / Detector array name                            
WINNO   =                    0 /  Win no (starting at 0) within this study in th  
L2WINNO =                    0 /  Win no (starting at 0) within this study in L2  
WINTABID=                   56 / On-board index of 1st window of merged group   
MISOWIN =                 2905 / MISO ID of 1st window of merged group          
WINSHIFT=                   -9 / [pixel] Win redshift rel to win 2905 base pos.   
SLIT_ID =                    2 / Slit ID (0-3)                                  
SLIT_WID=                    4 / [arcsec] Slit width                            
DUMBBELL=                    0 / 0/1/2: not a dumbbell/lower dumbbel/upper dumbb  
                                                                                
WAVEUNIT=                   -9 / Power of 10 by which the metre is multiplied   
WAVEREF = 'vacuum  '           / Wavelengths are given in vacuum                
WAVEMIN =        69.9716028000 / [nm] Left edge of first read detector pixel    
WAVEMAX =        70.7517388000 / [nm] Right edge of last read detector pixel    
WINWIDTH=       0.780136000000 / [nm] Window width                              
                                                                                
BTYPE   = '        '           / Type of data                                   
UCD     = '        '           / Unified Content Descriptors v1.23              
BUNIT   = '        '           / Physical units of calibrated data              
                                                                                
NTOTPIX =              3085312 / Number of potentially usable pixels excl padded  
NDATAPIX=              3085312 / Number of usable pixels excl padded/NaN/NSATPIX  
NSATPIX =                    0 / Number of saturated pixels before geom. corr.   
NLOSTPIX=                    0 / Number of NaN pix after geom corr. excl. padded  
NAPRXPIX=                    0 / Number of approx. pix. b.f. geo. corr., now NaN  
                                                                                
PCT_DATA=              100.000 / NDATAPIX/NTOTPIX*100                           
PCT_SATP=              0.00000 / NSATPIX/ NTOTPIX*100                           
PCT_LOST=              0.00000 / NLOSTPIX/NTOTPIX*100                           
PCT_APRX=              0.00000 / NAPRXPIX/NTOTPIX*100                           
                                                                                
DATAMIN =            -0.390512 / [W/m2/sr/nm] Minimum data value                
DATAMAX =              8.44728 / [W/m2/sr/nm] Maximum data value                
DATAMEAN=      0.0238556372934 / [W/m2/sr/nm] Mean    data value                
DATAMEDN=            0.0137487 / [W/m2/sr/nm] Median  data value                
DATAP01 =           -0.0256244 / [W/m2/sr/nm] 1st  percentile of data values    
DATAP10 =          -0.00759536 / [W/m2/sr/nm] 10th percentile of data values    
DATAP25 =           0.00204071 / [W/m2/sr/nm] 25th percentile of data values    
DATAP75 =            0.0297144 / [W/m2/sr/nm] 75th percentile of data values    
DATAP90 =            0.0600607 / [W/m2/sr/nm] 90th percentile of data values    
DATAP95 =            0.0962647 / [W/m2/sr/nm] 95th percentile of data values    
DATAP98 =             0.160016 / [W/m2/sr/nm] 98th percentile of data values    
DATAP99 =             0.218973 / [W/m2/sr/nm] 99th percentile of data values    
DATARMS =      0.0462931507839 / [W/m2/sr/nm] sqrt(sum((data-DATAMEAN)^2)/N)    
DATANRMS=        1.94055393342 / Normalised RMS dev: DATARMS/DATAMEAN           
DATAMAD =      0.0256890543649 / [W/m2/sr/nm] MeanAbsDev sum(abs(data-DATAMEAN))  
DATASKEW=        9.51752361591 / Data skewness                                  
DATAKURT=        793.826716923 / Data kurtosis                                  
                                                                                
PXBEG1  =                   64 / [pixel] First read-out pixel in X dimension    
PXEND1  =                    1 / [pixel] Last  read-out pixel in X dimension    
PXBEG2  =                  101 / [pixel] First read-out pixel in Y dimension    
PXEND2  =                  868 / [pixel] Last  read-out pixel in Y dimension    
PXBEG3  =                   42 / [pixel] First read-out pixel in dispersion dim.  
PXEND3  =                  105 / [pixel] Last  read-out pixel in dispersion dim.  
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
                                                                                
CTYPE1  = 'FIT PARAMETER'      /  Type of 1st coordinate                        
CNAME1  = 'Parameter'          /  Name of 1st coordinate                        
CUNIT1  = '        '           /  Units for 1st coordinate (for CRVAL1, CDELT1)    
CRVAL1  =              1.00000 /  [] 1st coordinate of reference point          
CDELT1  =              1.00000 /  [] Increment of 1st coord at ref point        
CRPIX1  =              1.00000 /  [pixel] 1st pixel index of reference point    
PC1_1   =              1.00000 /  Default value, no rotation                    
CRDER1  =       0.260913621151 / [arcsec] Mean stddev of Solar X                
CWERR1  =       0.831914880590 / [arcsec] Max absolute distortion, Solar X      
CWDIS1  = 'Lookup  '           / Type of WCS distortion correction              
DW1     = 'EXTVER: 1'          / Extension version                              
DW1     = 'NAXES: 1'           / Axes in the distorion array                    
DW1     = 'AXIS.1: 1'          / Correction of Solar X                          
DW1     = 'ASSOCIATE: 1'       / Association stage is pixel coordinates         
DW1     = 'APPLY: 6'           / Application stage is world coordinates         
                                                                                
CTYPE2  = 'HPLN-TAN'           /  Type of 2nd coordinate                        
CNAME2  = 'Helioprojective longitude (Solar X), increases towards Solar West' /   
CUNIT2  = 'arcsec  '           /  Units for 2nd coordinate (for CRVAL2, CDELT2)   
CRVAL2  =       -69.3370704697 /  [arcsec] 2nd coordinate of reference point    
CDELT2  =        4.00000000000 /  [arcsec] Increment of 2nd coord at ref point  
CRPIX2  =        32.5000000000 /  [pixel] 2nd pixel index of reference point    
PC2_2   =       0.998509874810 /  Non-default value due to CROTA degrees S/C rol  
PC2_3   =     -0.0149798297031 /  Contribution of dim 3 to coord 2 due to roll   
CRDER2  =       0.267700065405 / [arcsec] Mean stddev of Solar Y                
CWERR2  =       0.756495296793 / [arcsec] Max absolute distortion, Solar Y      
CWDIS2  = 'Lookup  '           / Type of WCS distortion correction              
DW2     = 'EXTVER: 2'          / Extension version                              
DW2     = 'NAXES: 1'           / Axes in the distorion array                    
DW2     = 'AXIS.2: 1'          / Correction of Solar Y                          
DW2     = 'ASSOCIATE: 1'       / Association stage is pixel coordinates         
DW2     = 'APPLY: 6'           / Application stage is world coordinates         
                                                                                
CTYPE3  = 'HPLT-TAN'           /  Type of 3rd coordinate                        
CNAME3  = 'Helioprojective latitude (Solar Y), increases towards Solar North' /   
CUNIT3  = 'arcsec  '           /  Units for 3rd coordinate (for CRVAL3, CDELT3)   
CRVAL3  =       -76.1737073482 /  [arcsec] 3rd coordinate of reference point    
CDELT3  =        1.09800000000 /  [arcsec] Increment of 3rd coord at ref point   
CRPIX3  =        415.500000000 /  [pixel] 3rd pixel index of reference point    
PC3_2   =       0.198802654312 /  Contribution of dim 2 to coord 3 due to roll  
PC3_3   =       0.998509874810 /  Non-default value due to CROTA degrees S/C rol  
                                                                                
CTYPE4  = 'UTC     '           / Type of 4th coordinate                         
CNAME4  = 'Time (Degenerate Dimension)' / Description of 4th coordinate         
CUNIT4  = 's       '           / Units for 4th coordinate (for CRVAL4, CDELT4)   
CRVAL4  =        647.875000000 / [s] 4th coord of ref point, relative to DATEREF  
CDELT4  =        1.00000000000 / [s] Degenerate dimension; default value        
CRPIX4  =              1.00000 / [pixel] 4th pixel index of reference point     
PC4_4   =              1.00000 / Default value, no rotation                     
PC4_2   =       -20.2500000000 /  Contribution of dim 2 to coord 4 due to roll   
PC4_1   =       -20.2500000000 / Contribution of dimension 1 to coordinate 4    
                                                                                
                                                                                
           ----------------------------------------                             
           | Keywords describing processing steps |                             
           ----------------------------------------                             
PRSTEP1 = 'COMPRESSION'        / Type of processing, step 1                     
PRPROC1 = 'JPEG Compression (On-board)' / Name of procedure, step 1             
                                                                                
PRSTEP2 = 'TELEMETRY-PARSING'  / XML decoding, decompression if applicable, etc   
PRPROC2 = 'spice_process_telemetry.pro' / Name of procedure, step 2             
PRPVER2 = '03.06.00'           / Version of procedure, step 2                   
PRLIB2A = 'uio-spice-pipeline' / Software library containing PRPROC2            
                                                                                
PRSTEP3 = 'PIXEL-LEVEL-OFFSET-SUBTRACTION' / Type of processing, step 3         
PRPROC3 = 'spice_l0_to_l1.pro' / Name of procedure, step 3                      
PRPVER3 = '03.06.00'           / Version of procedure, step 3                   
PRPARA3 =                  200 / Parameters for PRPROC3                         
PRLIB3A = 'uio-spice-pipeline' / Software library containing PRPROC3            
                                                                                
PRSTEP4 = 'INSTRUMENT-Y-COORDINATE-CORRECTION' / Type of processing, step 4     
PRPROC4 = 'correct_spice_offset_relative_to_spacecraft' / Name of procedure, ste  
PRPVER4 = '1.0     '           / Version of procedure, step 4                   
PRPARA4 = 'delta_instrument_x=-68.993702' / =T_GRAT*0.46-85.0, param for PRPROC4  
PRLIB4A = 'uio-spice-pipeline' / Software library containing PRPROC4            
                                                                                
PRSTEP5 = 'INSTRUMENT-X-COORDINATE-CORRECTION' / Type of processing, step 5     
PRPROC5 = 'correct_spice_offset_relative_to_spacecraft' / Name of procedure, ste  
PRPVER5 = '1.0     '           / Version of procedure, step 5                   
PRPARA5 = 'delta_instrument_y=-72.4' / =constant, parameter for PRPROC5         
PRLIB5A = 'uio-spice-pipeline' / Software library containing PRPROC5            
                                                                                
PRSTEP6 = 'DARK-SUBTRACTION'   / Type of processing, step 6                     
PRPROC6 = 'spice_prep_dark_offset_correction.pro' / Name of procedure, step 6    
PRPVER6 = '1.8     '           / Version of procedure, step 6                   
PRPARA6 = 'SPIOBSID_of_dark=184549579                                         &'  
CONTINUE  'RASTERNO_of_dark=6' / Parameters for PRPROC6                         
PRLIB6A = 'uio-spice-pipeline' / Software library containing PRPROC6            
                                                                                
PRSTEP7 = 'FLATFIELDING'       / Type of processing, step 7                     
PRPROC7 = 'spice_prep_flat_field_correction.pro' / Name of procedure, step 7     
PRPVER7 = '1.3     '           / Version of procedure, step 7                   
PRPARA7 = 'ground-calibration flat field' / Parameters for PRPROC7              
PRLIB7A = 'uio-spice-pipeline' / Software library containing PRPROC7            
                                                                                
PRSTEP8 = 'SPATIAL-SPECTRAL-DISTORTION-CORRECTION' / Type of processing, step 8   
PRPROC8 = 'spice_prep_distortion_correction.pro' / Name of procedure, step 8    
PRPVER8 = '2.2     '           / Version of procedure, step 8                   
PRPARA8 = 'distortion correction matrix version: 2021-09-08' / Parameters for PR  
PRLIB8A = 'uio-spice-pipeline' / Software library containing PRPROC8            
                                                                                
PRSTEP9 = 'RADIOMETRIC-CALIBRATION' / Type of processing, step 9                
PRPROC9 = 'spice_prep_radiometric_calibration.pro' / Name of procedure, step 9   
PRPVER9 = '1.6     '           / Version of procedure, step 9                   
PRPARA9 = 'based on comparison to QS SUMER spectrum' / Parameters for PRPROC9    
PRLIB9A = 'uio-spice-pipeline' / Software library containing PRPROC9            
                                                                                
PRSTEP10= 'WINDOW-CONCATENATION' / Type of processing, step 10                  
PRPROC10= 'spice_prep.pro'     / Name of procedure, step 10                     
PRPVER10= '        '           / Version of procedure, step 10                  
PRPARA10= '   WINNOs_of_concatenated_windows=[0,1],                           &'  
CONTINUE  'WINTABIDs_of_concatenated_windows=[56,66],                         &'  
CONTINUE  ' MISOWINs_of_concatenated_windows=[2905,2906],                     &'  
CONTINUE  ' EXTNAMEs_of_concatenated_windows="O III 703 / Mg IX 706 - SH,O III&'  
CONTINUE  ' 703 / Mg IX 706 - LH"                      &' / Parameters for      
CONTINUE  '' / PRPROC10                                                         
PRLIB10A= 'uio-spice-pipeline' / Software library containing PRPROC10           
                                                                                
PRSTEP11= 'PARAMETER-FITTING'  /  Processing step type                          
PRPROC11= 'spice_data::create_l3_file' /  Name of procedure performing PRSTEP11   
PRPVER11=                    4 /  Version of procedure PRPROC11                 
PRPARA11= 'LINE_LIST = 0,                                                     &'  
CONTINUE  'MASKING   = 1,                                                     &'  
CONTINUE  'FITTING   = 1,                                                     &'  
CONTINUE  'POSITION  = 0,                                                     &'  
CONTINUE  'VELOCITY  = 0.00000,                                               &'  
CONTINUE  'POSSIBLE_MANUAL_EDITING = 0' /  Parameters for PRPROC11              
PRLIB11A= 'solarsoft/so/spice/idl/quicklook' /  Software library containing PRPR  
                                                                                
PRSTEP12= 'PARAMETER-FITTING'  /  Processing step type                          
PRPROC12= 'spice_gt_peaks'     /  Name of procedure performing PRSTEP12         
PRPVER12=                    1 /  Version of procedure PRPROC12                 
PRLIB12A= 'solarsoft/so/spice/idl/quicklook' /  Software library containing PRPR  
                                                                                
                                                                                
           -------------------------------------------------                    
           | Hardware and software processing environment  |                    
           -------------------------------------------------                    
PRENV2  = '  Kernel: Linux                                                    &'  
CONTINUE  '  Kernel release number: 3.10.0-1160.81.1.el7.x86_64               &'  
CONTINUE  '  Architecture: x86_64                                             &'  
CONTINUE  '  Host name: astro-sdc-fs.uio.no                                   &'  
CONTINUE  '  OS: Red Hat Enterprise Linux Server release 7.9 (Maipo)          &'  
CONTINUE  '  CPU: Intel(R) Xeon(R) CPU E5-2630L v4 @ 1.80GHz                  &'  
CONTINUE  '  IDL 8.8.2 (Apr 06 2022 (430118)), memory bits: 64, file offset bi&'  
CONTINUE  'ts: 64      ' / Hardware and software                                
                                                                                
                                                                                
           ----------------------------------------------                       
           | SOLARNET keywords, and additional keywords |                       
           ----------------------------------------------                       
SOLARNET=                    1 /  Fully/Partially/No SOLARNET compliant (1/0.5/-  
OBS_HDU =                    2 /  HDU contains SOLARNET Type P data             
PARENT  = 'solo_L2_spice-n-ras_20230404T040302_V02_184549660-000.fits' /  L2 fil  
FILE_RAW= 'sc_2023_04_03.xml;sc_2023_04_04.xml' / Telemetry file                
INFO_URL= 'https://spice.ias.u-psud.fr/' / URL to additional information        
                                                                                
                                                                                
           ----------------------------                                         
           | Solar Ephemeris Keywords |                                         
           ----------------------------                                         
DSUN_OBS=        48849360806.8 / [m]  S/C distance from Sun                     
DSUN_AU =       0.326537822945 / [AU] S/C distance from Sun                     
RSUN_ARC=        2937.37138274 / [arcsec] Apparent photospheric Solar radius    
RSUN_REF=          6.95700E+08 / [m]      Assumed  photospheric Solar radius    
SOLAR_B0=       -7.36023862786 / [deg] Tilt angle of Solar North toward S/C     
SOLAR_P0=       -24.6644742935 / [deg] S/C Celestial North to Solar North angle   
SOLAR_EP=       -5.89431139304 / [deg] S/C Ecliptic  North to Solar North angle   
CAR_ROT =                 2269 / Carrington rotation number                     
HGLT_OBS=       -7.36023862786 / [deg] S/C Heliographic latitude (B0 angle)     
HGLN_OBS=        26.0795221780 / [deg] S/C Heliographic longitude               
CRLT_OBS=       -7.36023862786 / [deg] S/C Carrington   latitude (B0 angle)     
CRLN_OBS=        243.538777462 / [deg] S/C Carrington   longitude (L0 angle)    
HEEX_OBS=        43940489118.5 / [m]   S/C Heliocentric Earth Ecliptic X        
HEEY_OBS=        21177951988.9 / [m]   S/C Heliocentric Earth Ecliptic Y        
HEEZ_OBS=       -2643447903.40 / [m]   S/C Heliocentric Earth Ecliptic Z        
HCIX_OBS=       -39356374238.3 / [m]   S/C Heliocentric Inertial X              
HCIY_OBS=        28251968959.4 / [m]   S/C Heliocentric Inertial Y              
HCIZ_OBS=       -6257963564.02 / [m]   S/C Heliocentric Inertial Z              
HCIX_VOB=       -22303.6970388 / [m/s] S/C Heliocentric Inertial X Velocity     
HCIY_VOB=       -59016.8071960 / [m/s] S/C Heliocentric Inertial Y Velocity     
HCIZ_VOB=        5463.80121157 / [m/s] S/C Heliocentric Inertial Z Velocity     
HAEX_OBS=        51931.7042351 / [m]   S/C Heliocentric Aries Ecliptic X        
HAEY_OBS=       -36183.8454255 / [m]   S/C Heliocentric Aries Ecliptic Y        
HAEZ_OBS=       -2029.52761838 / [m]   S/C Heliocentric Aries Ecliptic Z        
HEQX_OBS=        43514228295.3 / [m]   S/C Heliocentric Earth Equatorial X      
HEQY_OBS=        21298119145.4 / [m]   S/C Heliocentric Earth Equatorial Y      
HEQZ_OBS=       -6257963564.02 / [m]   S/C Heliocentric Earth Equatorial Z      
GSEX_OBS=        105639534724. / [m]   S/C Geocentric   Solar Ecliptic X        
GSEY_OBS=       -21177951988.9 / [m]   S/C Geocentric   Solar Ecliptic Y        
GSEZ_OBS=       -2643447903.40 / [m]   S/C Geocentric   Solar Ecliptic Z        
OBS_VR  =       -16862.8718204 / [m/s] Radial velocity of S/C away from the Sun   
EAR_TDEL=        336.001324742 / [s] Time(Sun to Earth)-Time(Sun to S/C)        
SUN_TIME=        162.943928385 / [s] Time(Sun centre to S/C)                    
DATE_EAR= '2023-04-04T04:08:38.347' / [UTC] DATE-BEG + EAR_TDEL                 
DATE_SUN= '2023-04-04T04:00:19.402' / [UTC] DATE-BEG - SUN_TIME                 
                                                                                
                                                                                
           ----------------------------------------------------------------     
           | Keywords describing window placement on destretched detector |     
           ----------------------------------------------------------------     
PXPOS2  =              512.500 / [pixel] Central pixel in Y dimension           
PXPOS3  =              86.5000 / [pixel] Central pixel in dispersion dimension  
                                                                                
                                                                                
           -------------------------                                            
           | HISTORY and checksums |                                            
           -------------------------                                            
HISTORY process_request.pro                                                     
HISTORY spice_process_telemetry.pro                                             
HISTORY spice_l0_to_l1.pro                                                      
HISTORY spice_prep.pro                                                          
DATASUM = '1555051137'         / data unit checksum updated 2023-06-27T12:46:21   
CHECKSUM= 'U99KU89HU89HU89H'   / HDU checksum updated 2023-06-27T12:46:21       
HISTORY ANA_HISTORY: Created 27-Jun-2023 14:45:12.00;       (/mn/stornext/u3/maw  
END                                                                             
