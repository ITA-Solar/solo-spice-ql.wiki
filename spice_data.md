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

* [[SPICE_DATA::help|spice_data_help]]
* [[SPICE_DATA::xcfit_block|spice_data_xcfit_block]]
* [[SPICE_DATA::create_l3|spice_data_create_l3]]
* [[SPICE_DATA::get_window_data|spice_data_get_window_data]]
* [[SPICE_DATA::get_one_image|spice_data_get_one_image]]
* [[SPICE_DATA::descale_array|spice_data_descale_array]]
* [[SPICE_DATA::get_window_index|spice_data_get_window_index]]
* [[SPICE_DATA::get_window_position|spice_data_help]]
* [[SPICE_DATA::get_header_keyword|spice_data_get_header_keyword]]
* [[SPICE_DATA::get_header|spice_data_help]]
* [[SPICE_DATA::get_number_windows|spice_data_help]]
* [[SPICE_DATA::get_title|spice_data_help]]
* [[SPICE_DATA::get_obs_id|spice_data_help]]
* [[SPICE_DATA::get_start_time|spice_data_help]]
* [[SPICE_DATA::get_end_time|spice_data_help]]
* [[SPICE_DATA::get_sit_and_stare|spice_data_help]]
* [[SPICE_DATA::get_level|spice_data_help]]
* [[SPICE_DATA::get_variable_unit|spice_data_help]]
* [[SPICE_DATA::get_variable_type|spice_data_help]]
* [[SPICE_DATA::get_satellite_rotation|spice_data_help]]
* [[SPICE_DATA::get_missing_value|spice_data_help]]
* [[SPICE_DATA::get_ccd_size|spice_data_help]]
* [[SPICE_DATA::get_window_id|spice_data_help]]
* [[SPICE_DATA::show_lines|spice_data_help]]
* [[SPICE_DATA::get_number_exposures|spice_data_help]]
* [[SPICE_DATA::get_number_y_pixels|spice_data_help]]
* [[SPICE_DATA::get_exposure_time|spice_data_help]]
* [[SPICE_DATA::get_axis_title|spice_data_help]]
* [[SPICE_DATA::get_instr_x_vector|spice_data_help]]
* [[SPICE_DATA::get_instr_y_vector|spice_data_help]]
* [[SPICE_DATA::get_lambda_vector|spice_data_help]]
* [[SPICE_DATA::get_time_vector|spice_data_help]]
* [[SPICE_DATA::get_xcen|spice_data_help]]
* [[SPICE_DATA::get_ycen|spice_data_help]]
* [[SPICE_DATA::get_fovx|spice_data_help]]
* [[SPICE_DATA::get_fovy|spice_data_help]]
* [[SPICE_DATA::get_wcs_coord|spice_data_help]]
* [[SPICE_DATA::get_resolution|spice_data_help]]
* [[SPICE_DATA::get_spatial_binning|spice_data_help]]
* [[SPICE_DATA::get_spectral_binning|spice_data_help]]
* [[SPICE_DATA::check_window_index|spice_data_help]]
* [[SPICE_DATA::has_dumbbells|spice_data_help]]
* [[SPICE_DATA::get_dumbbells_index|spice_data_help]]
* [[SPICE_DATA::read_file|spice_data_help]]
* [[SPICE_DATA::get_filename|spice_data_help]]
* [[SPICE_DATA:: get_bintable_ttypes |spice_data_ get_bintable_ttypes]]
* [[SPICE_DATA::get_bin_column_data|spice_data_get_bin_column_data]]
