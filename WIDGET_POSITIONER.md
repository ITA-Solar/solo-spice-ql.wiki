# INIT

The INIT function initialises the WIDGET_POSITIONER object.

```
wp_object = WIDGET_POSITIONER( WIDGET [, PARENT=PAREN] )
```

## INPUTS
### WIDGET
The ID of the widget to be positioned. Can also be set later with method 'SET_WIDGET'.
### PARENT
The ID of the parent widget to which the widget should get a certain position. Optional, but if provided then the parent widget must be realised already. If not provided the widget will be positioned relative to upper left corner of display. Can also be set later with method 'set_parent'.

## OUTPUT
1 (True) if initialization succeeded, 0 (False) otherwise.



# HELP

This routine prints out information about the class, such as name, location of definition file and version if there is a line in the header comment beginning with '$ID: ' (comes from CVS). Then it prints out each procedure and function that has a comment line right after the definition.

```
wp_object->HELP [, /DESCRIPTION]
```

## KEYWORD
### DESCRIPTION
If set, the header info of the class will also be printed.
