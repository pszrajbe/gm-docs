# Implementing Scalar Functions

The following implementation rules should be followed when creating
scalar functions and their properties and methods.

If the **Validate** method guarantees that all input parameters of the
function have **IsMultipleValues** set to False, **IsMultipleValues**
will always return False. In this case, **EOF** is never invoked, and
**MoveNext** is not invoked. The method **Reset** is always invoked,
regardless of whether the function **IsMultipleValues** returns True or
False. If the **IsMultipleValues** method delegates the functionality to
the input, then the methods **EOF**, **MoveNext**, and **Reset** must be
implemented similar to following examples:

**IsMultipleValues**

This property is True when at least one parameter has the
**IsMultipleValues** property set to True. If the function does not have
a parameter, the function returns False.

` Result = False`\
`for each P in FunctionParameters`\
`  if P.IsMultipleValues then`\
`    Result = True`\
`    exit For`\
`  end if`\
`next P`\

**EOF**

This property is set to True when all parameters that have set
**IsMultipleValues** to True have **EOF** set to True.

` Result = True`\
`For each P in FunctionParameters`\
`  if P.IsMultipleValues then`\
`    if not P.EOF then`\
`      Result = False`\
`      exit`\
`    end if`\
`  end if`\
`next P`\

**MoveNext**

The method **MoveNext** delegates movement to the input parameter.

` For each P in FunctionParameters`\
`  if P.IsMultipleValues and not P.EOF then`\
`    P.MoveNext`\
`  end if`\
`next P`\

**Reset**

The method **Reset** resets input parameters.

` For each P in FunctionParameters`\
`  P.Reset`\
`next P`\

**Validate**

The method **Validate** validates input parameters and their count, and
the **Type**, **SubType**, and **IsMultipleValues** properties.
