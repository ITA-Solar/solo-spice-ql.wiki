# SPICE_XCFIT_BLOCK Plan

SPICE_XCFIT_BLOCK can be called via the SPICE_DATA method xcfit_block
```
IDL> obj = obj_new('spice_data', spice_file)
IDL> ana = obj->xcfit_block(window_index)
```

or soon via a button in the widget 'SPICE_XCONTROL'
see here for [method code](https://github.com/ITA-Solar/solo-spice-ql/blob/3bdcc77fbece10e5603c2582529c9b3449b5df6d/objects/spice_data__define.pro#L122)


## Input used so far

- Lambda: 
```
lambda = self->get_wcs_coord(window_index, /lambda)
lambda = transpose(lambda, [2, 0, 1, 3])
```
this SPICE_DATA method uses 'wcs_get_coord' and 'fitshead2wcs' from solarsoft.

- Data:
```
data = self->get_window_data(window_index, /load)
data = transpose(data, [2, 0, 1, 3])
```

- Missing:
```
miss = self->get_missing_value()
```
this is taken from the keyword 'BLANK' or else NAN (I think NAN causes problems in cfit).

- Weights:
```
weights = make_array(size_data[3], size_data[1], size_data[2], size_data[4], value=1.0)
```


## FIT input

The FIT parameter is so far not provided, and thus xcfit_block adds the default background fit only. But this is not what we want, and I guess that we want **some default fit curves here as input**. 
- Where should these fit curves come from?
- These would need to be specific to the wavelength range of the input window, right?


## When exiting xcfit_block

When user exits the xcfit_block widget (with or without saving ana file), the program returns to xcfit_block method of SPICE_DATA object. And there I'll get most of the relevant info, i.e. I get:
- lambda (unchanged)
- data (unchanged)
- weights (possibly changed)
- fit (possibly changed)
- miss (unchanged)
- result (populated)
- residual (populated)
- include (populated)
- const (populated)

Fields I don't get, which are also part of an ana file:
- history (string array)
- filename (string)
- datasource (string)
- definition (string)
- label (string)
- origin (?) (undefined in example eis file)
- scale (?) (undefined in example eis file)
- phys_scale (?) (undefined in example eis file)
- dimnames (?) (undefined in example eis file)
