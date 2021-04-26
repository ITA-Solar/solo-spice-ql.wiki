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
