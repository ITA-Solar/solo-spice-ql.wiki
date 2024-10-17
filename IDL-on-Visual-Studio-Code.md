This page describes the pros and cons of the IDL plugin's auto-formatting feature in Visual Studio Code.

# Code formatting

## Setup

If we want to use autoformatting of the code, it makes sense to allow the plugin to format on save. See here for how to do it:

https://interactive-data-language.github.io/vscode-idl/code-comments/formatting/setup.html

It is possible to disable the 'format-on-save' feature. At the developers' request, a button does the formatting.
However, then the code won't always be formatted.

## Formatting configuration

I would keep the default values for the formatting as given here:

https://interactive-data-language.github.io/vscode-idl/code-comments/formatting/configuration.html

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
