###### Data Types {#t182690 .heading6}

For evaluating expressions, the standard data types defined in the GDO
specification are used. These types are:

- gdbBoolean
- gdbByte
- gdbInteger
- gdbLong
- gdbCurrency
- gdbSingle
- gdbDouble
- gdbDate
- gdbText
- gdbLongBinary
- gdbMemo
- gdbGuid
- gdbSpatial
- gdbGraphic

Identifiers may reference fields of any of these types, constants may be
fixed values of any of these types, and functions may return values of
any of these types.

Some operators and functions are limited in the range of input types
against which they operate. For more information see the section on each
operator or function.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Expressions are used in two
environments. One is in the functional attribute system which produces
new GDO fields. The other location is in the style system where
expressions can be optionally given to drive characteristics of styles.
In the second case there is a new unique behavior for gdbBoolean field
types. GDO boolean fields do not support the notion of a NULL value. It
is either TRUE or FALSE. However, NULL values are important in the
result of an expression for styles as it indicates that a default
property should be used instead of the expression value.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Functions](183109.htm){target="_self"}                               |
|                                                                       |
| [Expression Functions](expression_functions.htm){target="_self"}      |
|                                                                       |
| [Identifiers](faidentifiers.htm){target="_self"}                      |
|                                                                       |
| [Operands](operands.htm){target="_self"}                              |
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
