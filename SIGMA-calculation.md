# Keywords describing sigma

New keywords that completely describe how to calculate SIGMA. These will be added to SPICE level 3 files.

    SIGMADAT  = 'sqrt((DATA>0)*RADCAL*GAIN*NOISEFAC^2 + READNOIS^2*NBIN*READFAC + DARKCURR*DARKNFAC*XPOSURE*NBIN)

    GAIN     = xx.xx   / [DN/photon] Camera conversion gain
    NOISEFAC = xx.xx   / Intensifier noise factor
    READNOIS = xx.xx   / Readout noise
    READFAC = 1 or 2   / Readout noise factor
    DARKCURR = xx.xx   / [ ... ] Dark current
    DARKNFAC = 1 or 2  / Dark noise factor
    RADCAL   = xx.xx   / [ ... ] Radiometric calibration factor

DARKNFAC = 2 except if PRREFn = "combined_dark_xxx" (where n is from PRSTEPn = "DARK-SUBTRACTION")  
READFAC = 2 ? Or same rule as for DARKNFAC?  
RADCAL is actually a variable value, and we will use these variable values instead of the average, given in the header keyword. We will also save these variable values into the Level 3 file.

# Data < 0

Pixels with value < 0 will be set to 0 to calculate sigma.


# CR pixels

Set pixels affected by CR to NAN. There is / will be (?) a Pixellist in an HDU in level 2.

