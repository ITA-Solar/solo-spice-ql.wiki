# Description
This procedure creates images from level 3 data. The filename is constructed with this formula:  
  `filename = l3_filename + '_' + fns('##',hdr.l2winno) + '_' + fns('##',icomp+1) + '_' + param.name + '_' + image_type(see list below) + file-suffix`

It will create these images per fit parameter of each fit component for each window:
- 1 JPG image where data area has the original size (i.e. 1 pixel of data is 1 pixel in the image). (image_type='original')
- 1 PNG image without any axis of height 64 pixels. (image_type='64')

# Syntax
`result = function(arg1, arg2 [, optArg1] [, optInput=optInput] [, optOutput=optOutput] 
[, /keyword1] )`

or

`procedure, arg1, arg2 [, optArg1] [, optInput=optInput] [, optOutput=optOutput] 
[, /keyword1]`

# Return value
This blabla returns a string or a number.

# Arguments
## arg1
Some required input.
## arg2
Some required input.

# Optional Input
## optArg1
Some optional input.
## optInput
Some optional input, as a keyword.

# Optional Output
## optOutput
Some optional output, as a keyword.

# Keywords
## keyword1
If set, then something weird happens
