# Level 3 FITS file

- [Level 3 FITS file](#level-3-fits-file)
  * [[[Extension 0 - Data|level3_fits_file]]](#--extension-0---data-level3-fits-file--)
  * [Extension 1 - Result](#extension-1---result)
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



## [[Extension 2 - xxx|level3_fits_file_ext2]]
## [[Extension 3 - xxx|level3_fits_file_ext3]]
