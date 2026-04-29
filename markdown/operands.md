###### Operands {#t183110 .heading6}

Operands in an expression can be the following:

*Identifiers*---References to fields in which values vary for each
record.

*Constants*---Fixed values that are constant for each record.

*Functions*---Operations that take inputs and return values.

You can build an expression from combinations of these operands, joined
with operators.  For example, an expression can be a calculation, such
as:

``` preformatted
(price * 1.5)
```

or

``` preformatted
(price + sales_tax).
```

In an expression, you enclose character data values in single quotation
marks (\').  In the following expression the character literal B% is
used as the pattern for the LIKE clause:

``` preformatted
LastName LIKE ‘B%’.
```

In the following expression, the date value is enclosed in single
quotation marks:

``` preformatted
OrderDate = 'Sep 13 1996'.
```

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Functions](183109.htm){target="_self"}                               |
|                                                                       |
| [Expression Functions](expression_functions.htm){target="_self"}      |
|                                                                       |
| [Data Types](fadata_types.htm){target="_self"}                        |
|                                                                       |
| [Identifiers](faidentifiers.htm){target="_self"}                      |
|                                                                       |
| [Operators](faoperators.htm){target="_self"}                          |
|                                                                       |
| [Operator Precedence](faoperator_precedence.htm){target="_self"}      |
|                                                                       |
| [Table of Operators](fatable_of_operators.htm){target="_self"}        |
|                                                                       |
| [Functions](fafunctions.htm){target="_self"}                          |
|                                                                       |
| [Constants](faconstants.htm){target="_self"}                          |
|                                                                       |
| [Expressions](dp_expressions.htm){target="_self"}                     |
|                                                                       |
| [Reserved Keywords](fareserved_keywords.htm){target="_self"}          |
|                                                                       |
| [Additional Examples](additional_examples.htm){target="_self"}        |
|                                                                       |
| [Expression Function                                                  |
| Packages](ExpressionFunctionPackagesNew_1.htm){target="_self"}        |
+-----------------------------------------------------------------------+
