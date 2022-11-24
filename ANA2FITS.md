Source code: [ana2fits.pro](https://github.com/ITA-Solar/solo-spice-ql/blob/develop/utils/ana2fits.pro)

# Description
This procedure saves the content of one or more ANA structures into one FITS file. The FITS file will contain 7 extension per ANA, where the first contains the results, and the fit components as header keywords. The resulting FITS file can be converted into one or more ANA structures with the procedure [[FITS2ANA|FITS2ANA]].

The structure and keywords will be the same as a [[SPICE level 3 FITS file|Level-3-FITS-file#structure-of-a-level-3-spice-fits-file]] except that it won't have any of the level 2 keywords.

# Syntax
`ana2fits, ana, filepath_out= filepath_out [, data_id=data_id] [, HISTORY=HISTORY] [, LAMBDA=LAMBDA] [, INPUT_DATA=INPUT_DATA] [, WEIGHTS=WEIGHTS] [, FIT=FIT] [, RESULT=RESULT] [, RESIDUAL=RESIDUAL] [, INCLUDE=INCLUDE] [, CONST=CONST] [, FILENAME_ANA=FILENAME_ANA] [, DATASOURCE=DATASOURCE] [, DEFINITION=DEFINITION] [, MISSING=MISSING] [, LABEL=LABEL] [, /EXTENSION]`

# Arguments
## ana
The name and path of an ANA file or an ANA object. If this is not provided, then all of the optional inputs must be provided. If more than one ANA should be saved into one FITS file, then 'ana' must be provided as an array of either file paths or objects.
## filepath_out
Full path and filename of the resulting FITS file.
## data_id
A string vector of same length as 'ana', or if 'ana' is not provided scalar string. These strings are used to identify the data, i.e. they will be used in the extension names of the FITS file. Each dataset will get 7 extensions, which all have the same ID, but the extension name will be 'data_id'+' '+extension_type (='results', 'data', 'lambda', 'residuals', 'weights', 'includes', 'constants'). Default is the dataset numbers.

# Keywords
## EXTENSION
If set, then the first ANA's result array will be an extension, i.e. this should be set if the FITS file already exists and data should be appended. If not set, the first ANA's result array will be the primary header.

# Optional Inputs/Outputs
All of the following optional inputs must be provided if 'ana' is not provided. If 'ana' is provided, they will be overwritten and can be used as output.
## HISTORY
A string array.
## LAMBDA
An array of wavelength values. Either one value for every point in the data array, or a one-dimensional array to go with all the spectra in the data array.
## INPUT_DATA
Data Array. Up to 7-dimensional data array, with spectra along the first dimension.
## WEIGHTS
Weights to use in the fitting process. No default!
## FIT
The component fit structure.
## RESULT
The array to contain the result parameter values (and the Chi^2) values. May contain current results.
## RESIDUAL
Array to contain the residual. Same size as DATA, may be undefined on input.
## INCLUDE
Array to keep the INCLUDE status of each component at each point.
## CONST
Array to keep the CONST status of each parameter at each point.
## FILENAME_ANA
The filename of the ANA-file.
## DATASOURCE
A string.
## DEFINITION
A string.
## MISSING
The MISSING value, used to flag missing data points, and parameter values at points where the fit has been declared as "FAILED".
## LABEL
A string.
