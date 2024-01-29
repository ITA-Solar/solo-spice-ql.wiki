- [Extension 0 - Results (Fit components and parameters)](#extension-0---results--fit-components-and-parameters-)
  * [Data cube](#data-cube)
  * [Keywords](#keywords)
  * [Keywords describing the whole ANA](#keywords-describing-the-whole-ana)
  * [Keywords describing each component](#keywords-describing-each-component)
  * [Keywords describing each parameter in a component](#keywords-describing-each-parameter-in-a-component)
  * [Study parameters valid for all Obs-HDUs in this file](#study-parameters-valid-for-all-obs-hdus-in-this-file)
  * [Other keywords valid for all Obs-HDUs in this file](#other-keywords-valid-for-all-obs-hdus-in-this-file)
  * [Keywords valid for this HDU (WINDOW0_77.05)](#keywords-valid-for-this-hdu--window0-7705-)
  * [World Coordinate System (WCS) keywords](#world-coordinate-system--wcs--keywords)
  * [To be done](#to-be-done)
- [[[Extension 1 - Data|level3_fits_file_ext1]]](#--extension-1---data-level3-fits-file-ext1--)
- [[[Extension 2 - Lambda|level3_fits_file_ext2]]](#--extension-2---lambda-level3-fits-file-ext2--)
- [[[Extension 3 - Residuals|level3_fits_file_ext3]]](#--extension-3---residuals-level3-fits-file-ext3--)
- [[[Extension 4 - Weights|level3_fits_file_ext4]]](#--extension-4---weights-level3-fits-file-ext4--)
- [[[Extension 5 - Includes|level3_fits_file_ext5]]](#--extension-5---includes-level3-fits-file-ext5--)
- [[[Extension 6 - Constants|level3_fits_file_ext6]]](#--extension-6---constants-level3-fits-file-ext6--)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Extension 0 - Results (Fit components and parameters)

An example of a level 3 FITS file can be found [here](Level-3-FITS-file-Extension-0-%E2%80%90-Example)

## Data cube

This extension contains the results of the fit, performed by CFIT_BLOCK. Each parameter for each fit component is given for each pixel, where the dimensions are as follows:

- Raster: Fit-parameters + Chi^2, X, Y
- Sit-and_stare: Fit-parameters + Chi^2, X, Y, Time (where NAXIS2 = 1)

Fit parameters include the Chi-squared parameter as the last parameter.


## Keywords

    SOLARNET = Fully/Partially/No SOLARNET compliant (1/0.5/-1)
    OBS_HDU  = HDU contains (no) observational data or SOLARNET Type P data (0/1/2)

    EXTNAME  = Extension name              
    FILENAME = Filename    
    PGFILENA = Progenitor filename    
    PARENT   = Parent filename    
    PGEXTNAM = Extension name in progenitor file      

    RESEXT   = Extension name of results extension
    DATAEXT  = Extension name of data extension (this is a link to an external extension)
    XDIMXT1  = Extension name of 1st dimension absorbed by analysis
    WGTSEXT  = Extension name of weights extension
    INCLEXT  = Extension name of include extension
    CONSTEXT = Extension name of constant extension

    NXDIM    = Number of dimensions absorbed by analysis process
    XDIMTY1  = CTYPE of 1st dimension absorbed by analysis    
    NWIN     = Number of windows in level 3 file  
    WINNO    = Window number (starting at 0) within this study in this level 3 file
    LEVEL    = Data processing level     
    VERSION  = File version number
    DATE-BEG = Beginning of data acquisition
    INSTRUME = Instrument name                                                                       
    OBSRVTRY = Observatory name
    CREATOR  = Name of creator


## Keywords describing the whole ANA

    ANA_NCMP = Number of fit components, Min=1, Max=99

                                                            
## Keywords describing each component

    CMPTYPnn = Type of Fit component nn ('Polynomial', 'Gaussian', 'SSW comp_bgauss', 'SSW comp_voigt')  
    CMPNAMnn = Name of component nn  
    CMPSTRnn = Function string of component nn  
    CMPDESnn = Description of component nn  
    CMPMULnn = Indicates whether component nn is multiplicative  
    CMPINCnn = Indicates whether component nn is included in the fit  
    CMP_NPnn = Number of parameters for component nn ((n+1) for polynomials of order n, 3 for Gauss, 5 for broadened gauss, 4 for Voigt gauss, 1 for Chi-squared), Min 0, Max 27 ([ ,a,b...,z]).  


## Keywords describing each parameter in a component

    PNAMEnna = Name of parameter a (letter) for component nn  
    PUNITnna = Physical unit of parameter a (letter) for component nn  
    PDESCnna = Description of parameter a (letter) for component nn  
    PINITnna = Initial value of parameter a (letter) for component nn  
    PVALnna  = Value of parameter a (letter) for component nn  
    PMAXnna  = Maximum value of parameter a (letter) for component nn  
    PMINnna  = Minimum value of parameter a (letter) for component nn  
    PTRNAnna = Linear transformation coefficient A of parameter a (letter) for component nn in (e.g, Lambda = PRVALnna * PRTRAnna + PRTRBnna)  
    PTRNBnna = Linear transformation coefficient B of parameter a (letter) for component nn in (e.g, Lambda = PRVALnna * PRTRAnna + PRTRBnna)  
    PCONSnna = Indicates whether parameter a (letter) for component nn is constant  


                                                                                
## Keywords valid for this HDU
                                                                                
    BTYPE    = Type of data                                   
    BUNIT    = Physical units of calibrated data              

                                                                 
## World Coordinate System (WCS) keywords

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


## Processing steps                                               

  PRSTEP1 = 'COMPRESSION'        /   Type of processing, step 1                   
  PRPROC1 = 'JPEG Compression (On-board)' /   Name of procedure, step 1           
  PRSTEP2 = 'TELEMETRY-PARSING'  /   XML decoding, decompression if applicable, et  
  PRPROC2 = 'spice_process_telemetry.pro' /   Name of procedure, step 2           
  PRPVER2 = '03.06.01'           /   Version of procedure, step 2                 
  PRLIB2A = 'uio-spice-pipeline' /   Software library containing PRPROC2          
  PRSTEP3 = 'PIXEL-LEVEL-OFFSET-SUBTRACTION' /   Type of processing, step 3       
  PRPROC3 = 'spice_l0_to_l1.pro' /   Name of procedure, step 3                    
  PRPVER3 = '03.06.01'           /   Version of procedure, step 3                 
  PRPARA3 =                  200 /   Parameters for PRPROC3                       
  PRLIB3A = 'uio-spice-pipeline' /   Software library containing PRPROC3          
  PRSTEP4 = 'SPATIAL-COORDINATE-CORRECTION-X' /   Type of processing, step 4      
  PRPROC4 = 'correct_spice_offset_relative_to_spacecraft' /   Name of procedure, s  
  PRPVER4 = '1.0     '           /   Version of procedure, step 4                 
  PRPARA4 = 'delta_instrument_x=-65.231546' /   =T_GRAT*0.46-85.0, param for PRPRO  
  PRLIB4A = 'uio-spice-pipeline' /   Software library containing PRPROC4          
  PRSTEP5 = 'SPATIAL-COORDINATE-CORRECTION-Y' /   Type of processing, step 5      
  PRPROC5 = 'correct_spice_offset_relative_to_spacecraft' /   Name of procedure, s  
  PRPVER5 = '1.0     '           /   Version of procedure, step 5                 
  PRPARA5 = 'delta_instrument_y=-72.4' /   =constant, parameter for PRPROC5       
  PRLIB5A = 'uio-spice-pipeline' /   Software library containing PRPROC5          
  PRSTEP6 = 'DARK-SUBTRACTION'   /   Type of processing, step 6                   
  PRPROC6 = 'spice_prep_dark_offset_correction.pro' /   Name of procedure, step 6  
  PRPVER6 = '1.9     '           /   Version of procedure, step 6                 
  PRPARA6 = 'SPIOBSID_of_dark=218104052                                         &'  
  CONTINUE  'RASTERNO_of_dark=0' /   Parameters for PRPROC6                       
  PRLIB6A = 'uio-spice-pipeline' /   Software library containing PRPROC6          
  PRSTEP7 = 'FLATFIELDING'       /   Type of processing, step 7                   
  PRPROC7 = 'spice_prep_flat_field_correction.pro' /   Name of procedure, step 7  
  PRPVER7 = '1.4     '           /   Version of procedure, step 7                 
  PRPARA7 = 'ground-calibration flat field' /   Parameters for PRPROC7            
  PRLIB7A = 'uio-spice-pipeline' /   Software library containing PRPROC7          
  PRSTEP8 = 'BURN-IN-CORRECTION' /   Type of processing, step 8                   
  PRPROC8 = 'spice_prep_burnin_correction.pro' /   Name of procedure, step 8      
  PRPVER8 = '1.2     '           /   Version of procedure, step 8                 
  PRPARA8 = 'burn-in correction data version: 2023-06-15' /   Parameters for PRPRO  
  PRLIB8A = 'uio-spice-pipeline' /   Software library containing PRPROC8          
  PRSTEP9 = 'SPATIAL-SPECTRAL-DISTORTION-CORRECTION' /   Type of processing, step  
  PRPROC9 = 'spice_prep_distortion_correction.pro' /   Name of procedure, step 9  
  PRPVER9 = '2.3     '           /   Version of procedure, step 9                 
  PRPARA9 = 'distortion correction matrix version: 2021-09-08' /   Parameters for  
  PRLIB9A = 'uio-spice-pipeline' /   Software library containing PRPROC9          
  PRSTEP10= 'RADIOMETRIC-CALIBRATION' /   Type of processing, step 10             
  PRPROC10= 'spice_prep_radiometric_calibration.pro' /   Name of procedure, step 1  
  PRPVER10= '1.6     '           /   Version of procedure, step 10                
  PRPARA10= 'based on comparison to QS SUMER spectrum' /   Parameters for PRPROC10  
  PRLIB10A= 'uio-spice-pipeline' /   Software library containing PRPROC10         
                                                                            
  PRSTEP11= 'PEAK-FINDING'       /  Processing step type, step 11                 
  PRPROC11= 'spice_gt_peaks'     /  Name of procedure performing PRSTEP11         
  PRPVER11=                    1 /  Version of procedure PRPROC11                 
  PRLIB11 = 'solarsoft/so/spice/idl/quicklook' /  Software library containing PRPR  
                                                                            
  PRSTEP12= 'LINE-FITTING'       /  Processing step type, step 12                 
  PRPROC12= 'spice_data::create_l3_file' /  Name of procedure performing PRSTEP12  
  PRPVER12=                    8 /  Version of procedure PRPROC12                 
  PRLIB12 = 'solarsoft/so/spice/idl/quicklook' /  Software library containing PRPR  
  PRPARA12= 'LINE_LIST = 0,                                                     &'  
  CONTINUE  'MASKING   = 1,                                                     &'  
  CONTINUE  'FITTING   = 1,                                                     &'  
  CONTINUE  'POSITION  = 0,                                                     &'  
  CONTINUE  'VELOCITY  = -999,                                                  &'  
  CONTINUE  'POSSIBLE_MANUAL_EDITING = 0' /  Parameters for PRPROC12              
  PRENV2  = 'Kernel: Linux                                                      &'  
  CONTINUE  'Kernel release number: 3.10.0-1160.90.1.el7.x86_64                 &'  
  CONTINUE  'Architecture: x86_64                                               &'  
  CONTINUE  'Host name: astro-sdc-fs.uio.no                                     &'  
  CONTINUE  'OS: Red Hat Enterprise Linux Server release 7.9 (Maipo)            &'  
  CONTINUE  'CPU: Intel(R) Xeon(R) CPU E5-2630L v4 @ 1.80GHz                    &'  
  CONTINUE  'IDL 8.8.2 (Apr 06 2022 (430118)), memory bits: 64, file offset bits&'  
  CONTINUE  ': 64      ' /   Hardware and software                                
  COMMENT FITS (Flexible Image Transport System) format is defined in 'Astronomy   
  COMMENT and Astrophysics', volume 376, page 359; bibcode 2001A&A...376..359H    
  HISTORY process_request.pro                                                     
  HISTORY spice_process_telemetry.pro                                             
  HISTORY spice_l0_to_l1.pro                                                      
  HISTORY spice_prep.pro                                                          
  HISTORY ANA:  > SPICE_CREATE_L3_DRIVER > SPICE_DATA::CREATE_L3_FILE                                    
  END                                                                             


## To be done


# [[Extension 1 - Data|level3_fits_file_ext1]]
# [[Extension 2 - Lambda|level3_fits_file_ext2]]
# [[Extension 3 - Residuals|level3_fits_file_ext3]]
# [[Extension 4 - Weights|level3_fits_file_ext4]]
# [[Extension 5 - Includes|level3_fits_file_ext5]]
# [[Extension 6 - Constants|level3_fits_file_ext6]]
