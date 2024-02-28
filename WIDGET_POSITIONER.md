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
