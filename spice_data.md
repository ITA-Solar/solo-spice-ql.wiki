# SPICE_DATA

SPICE_DATA is an IDL object that is instantiated with a SPICE FITS file. The object includes various methods to get and/or manipulate the data and header keywords from the FITS file. The object can be created in two ways:
```
IDL> obj = obj_new('spice_data', spice_file)
IDL> obj->help
```
The second line will print out all available methods of the object.

Alternatively, the object can be created using the function [[SPICE_OBJECT|spice_object]]:
```
IDL> obj = spice_object(spice_file)
IDL> obj->help
```

## Methods

* SPICE_DATA::help
* SPICE_DATA::get_window_data
* SPICE_DATA::get_one_image
* SPICE_DATA::descale_array
* SPICE_DATA::get_window_index
* SPICE_DATA::get_window_position
* SPICE_DATA::get_header_info
* SPICE_DATA::get_header
* SPICE_DATA::get_number_windows
* SPICE_DATA::get_title
* SPICE_DATA::get_obs_id
* SPICE_DATA::get_start_time
* SPICE_DATA::get_end_time
* SPICE_DATA::get_sit_and_stare
* SPICE_DATA::get_level
* SPICE_DATA::get_variable_unit
* SPICE_DATA::get_variable_type
* SPICE_DATA::get_satellite_rotation
* SPICE_DATA::get_missing_value
* SPICE_DATA::get_ccd_size
* SPICE_DATA::get_window_id
* SPICE_DATA::show_lines
* SPICE_DATA::get_number_exposures
* SPICE_DATA::get_number_y_pixels
* SPICE_DATA::get_exposure_time
* SPICE_DATA::get_axis_title
* SPICE_DATA::get_instr_x_vector
* SPICE_DATA::get_instr_y_vector
* SPICE_DATA::get_lambda_vector
* SPICE_DATA::get_time_vector
* SPICE_DATA::get_xcen
* SPICE_DATA::get_ycen
* SPICE_DATA::get_fovx
* SPICE_DATA::get_fovy
* SPICE_DATA::get_wcs_coord
* SPICE_DATA::get_resolution
* SPICE_DATA::get_spatial_binning
* SPICE_DATA::get_spectral_binning
* SPICE_DATA::has_dumbbells
* SPICE_DATA::get_dumbbells_index
* SPICE_DATA::read_file
* SPICE_DATA::get_filename
