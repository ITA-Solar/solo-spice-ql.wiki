This page describes the pros and cons of the IDL plugin's auto-formatting feature in Visual Studio Code.

# Code formatting

## Setup

If we want to use autoformatting of the code, it makes sense to allow the plugin to format on save. See here for how to do it:

https://interactive-data-language.github.io/vscode-idl/code-comments/formatting/setup.html

It is possible to disable the 'format-on-save' feature. At the developers' request, a button does the formatting.
However, then the code won't always be formatted.

## Formatting configuration

The description and default values of the formatting configuration can be found here:

https://interactive-data-language.github.io/vscode-idl/code-comments/formatting/configuration.html

We decided to use these values:

```
{
  "autoDoc": false,
  "autoFix": false,    -- NON-DEFAULT --
  "eol": "lf",
  "styleAndFormat": true,
  "tabWidth": 2,
  "style": {
    "quotes": "none",    -- NON-DEFAULT --
    "methods": "dot",
    "keywords": "lower",
    "properties": "camel",
    "control": "upper",    -- NON-DEFAULT --
    "numbers": "lower",
    "hex": "lower",
    "octal": "lower",
    "binary": "lower",
    "routines": "camel",    -- NON-DEFAULT --
    "routineMethods": "camel",
    "systemVariables": "lower",
    "structureNames": "pascal",
    "localVariables": "match"
  }
}
```

We don't want default values because:

- "autofix": It mainly adds COMPILE_OPT to each function and procedure if not present. If present, it doesn't change anything. If present it adds it with the option IDL2. It also corrects all brackets to square-brackets if it thinks they come after a variable. But this 'variable' may well be a function, but a real variable with the same name exists in the vicinity.
- "quotes": We don't like strings like 'I don''t like it', instead of "I don't like it"
- "control": It makes the code more readable if these control commands (IF, FOR, BEGIN, END) are in capital letters. Everything else is already in lower letters.
- "routines": some routine's definition is written in all capital letters, some not. Now they are all in lower letters.


## Add IDL paths

This option allows to add paths to the IDL path. It is important to include solarsoft to be able to run our software. That also means that these added paths will be parsed, whenever one starts Visual Studio Code. The more files, the longer it takes. So add here only the subdirectories of the solarsoft directory that you need.

E.g. 
```
  +/astro/local/opt/solasoft/hinode/eis
```

Stein Vidar plans to rsync those bits of the solarsoft library that we need to another location. We can then add this location instead.


## Ignore Problems

There is an option in the idl plugin extension settings (idl.problems.ignoreProblems) where it is possible to add some problems, which should never be reported. There we can add 
- no-comp-opt

 to get a lot less 'problems'.

In case you have the SPICE git repository in the IDL path, but outside of solarsoft, then you will get a lot of duplicate error messages. You can turn them off by adding:
- duplicate-func
- duplicate-pro

and possibly also:
- duplicate-func-method
- duplicate-pro-method

but then you may miss some real duplicates.



## Old notes

except for 'control', which I would set to 'Upper'.

Some notes:

### "methods": "dots" ( instead of "arrow", the old style )

```
a = object.MyMethod(b)
```
vs.
```
a = object->MyMethod(b)
```

The dot instead of the arrow is new (at least for me) and I was, at first, unsure and thought that the arrow indicates clearer that we want a method from a class and not a value from a structure. But the "dot" is much easier to write and in the context, it's clear whether we deal with a class/object or a structure. So I think we should go with the 'modern' format.

### "control": "upper" ( instead of "lower" as is the default in the plugin )

```
FUNCTION test_format_func, input1, asdf = asdf
  COMPILE_OPT IDL2

  IF keyword_set(asdf) THEN help, input1

  result = 0
  FOR j = 0, n_elements(input1) - 1 DO BEGIN
    result += j
  ENDFOR

  return, result
END
```

vs.

```
function test_format_func, input1, asdf = asdf
  compile_opt idl2

  if keyword_set(asdf) then help, input1

  result = 0
  for j = 0, n_elements(input1) - 1 do begin
    result += j
  endfor

  return, result
end
```

This parameter governs the look of 'control' elements, such as PRO, FUNCTION, END, IF, FOR.  
I think using uppercase letters for these elements makes the code more readable. Otherwise, we would have only lower letters and no upper letters in the whole code.

## Conclusion

I think that we should use Visual Studio Code together with the IDL plugin so that we can make use of the auto-formatter and possibly the GitHub copilot plugin. Furthermore, Visual Studio Code seems to be a good and widely used editor.

Everyone should then enable format on save and use the same configuration.

The switch should be done in a separate git branch, with no other changes involved. The amount of work is not that huge, it consists mainly of opening and saving all files that should be formatted.


# Auto documentation

The plugin also has the feature to auto-correct and -create the documentation.

https://interactive-data-language.github.io/vscode-idl/code-comments/auto_doc.html

This is by default disabled. And it can only be toggled on/off, there are no configuration parameters (yet?).

## Pro

- All input arguments and keywords are automatically added to the documentation, with a generic text. I like this, so it's easy to see when a (new) input argument is not described in the document.
- The documentation is formatted in a (semi-)consistent way. Only semi because user-defined paragraphs are not ordered.
- In Visual Studio Code this formatting leads to better coloring of the documentation, thus better readability.
- VScode shows info about input arguments and keywords when hovering over them, also within the procedure.
- Might be a good idea to check the documentation anyway

## Cons

- A lot of the solarsoft code already has a relatively consistent format for the documentation. But definitely not all of them.
- It would be quite `A LOT OF WORK` to integrate the current documentation into the new automatic one. Somebody would have to look at all the procedures and functions and make adjustments. I.e.
  - Copy content of arguments and keywords to proper place
  - Reformat the user defined paragraph
  - Order the user defined paragraph
  - Add missing descriptions of input
- The keywords and arguments are ordered alphabetically, this may affect the readability negatively. I.e. in spice_ingest the keywords were ordered into different paragraphs according to usage ('inputs', 'optional inputs', 'keywords', 'optional outputs'), see example below.

E.g. Documentation of spice_ingest

Now:

![spice_ingest docu before](https://github.com/user-attachments/assets/ff68f5ee-4015-4d73-b87c-c3cd01f6e736)


After AutoDoc:

![spice_ingest docu after autodoc](https://github.com/user-attachments/assets/3313ef3a-4b51-475b-b725-3f7c6c5db07b)


These two documentations would have to be integrated by hand, and it would look something like this in the end:

![spice_ingest docu after autodoc and after manual editing](https://github.com/user-attachments/assets/b987fab5-75e6-4693-9d8c-19e23634075f)


# Error message

'Unable to format code due to syntax error or problem in file'

- spice_fitshead2struct.pro
- spice_xcfit_block.pro
- spice_xcfit_block_old_ssw_version.pro
- 