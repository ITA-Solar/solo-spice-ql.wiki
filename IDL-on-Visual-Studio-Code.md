This page describes the pros and cons of the IDL plugin's auto-formatting feature in Visual Studio Code.

# Code formatting

## Setup

If we want to use autoformatting of the code, it makes sense to allow the plugin to format on save. See here for how to do it:

https://interactive-data-language.github.io/vscode-idl/code-comments/formatting/setup.html

It is possible to disable the 'format-on-save' feature. At the developers' request, a button does the formatting.
However, then the code won't always be consistently formatted.

## Formatting configuration

I would keep the default values for the formatter as given here:

https://interactive-data-language.github.io/vscode-idl/code-comments/formatting/configuration.html

except for 'control', which I would set to 'Upper'.

Some notes:

- "methods" : "dots" ( instead of "arrow" )
  this is new (at least for me) and I was first unsure, and thought that the arrow indicates clearer that we want a method from a class, and not a value from a structure. But then, first the "dot" is much easier to write and in the context it's clear whether we deal with a class/pbject or a structure.

- "control" : "upper" ( instead of "lower" as is default in the plugin )
  I think this makes the code more readable. Otherwise we would have only lower letters and no upper letters at all.


### Task formatting
may use upper?
check out. not possible to change in settings, possibly somewhere in json file?