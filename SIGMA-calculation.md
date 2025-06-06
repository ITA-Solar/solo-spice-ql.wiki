# Keywords describing sigma

At least in Level 3 for now in SPICE

    SIGMADAT  = 'sqrt(data*RADCAL*GAIN*NOISEFAC^2 + READNOIS^2*NBIN* + DARKCURR*DARKNFAC*XPOSURE*NBIN)

    GAIN     = xx.xx   / [DN/photon] Camera conversion gain
    NOISEFAC = xx.xx   / Intensifier noise factor
    READNOIS = xx.xx   / Readout noise
    DARKCURR = xx.xx   / [ ... ] Dark current
    DARKNFAC = 1 or 2. / Dark noise factor
    RADCAL   = xx.xx   / [ ... ] Radiometric calibration factor

