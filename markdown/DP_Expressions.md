###### Expressions {#t182692 .heading6}

An expression is a combination of operands and operators that GeoMedia's
functional attributes can evaluate to get a resulting value. The data
can be used in several different places, for example as part of the data
to retrieve (in a query) or as a search condition to look for data
meeting a set of criteria.

Operands in an expression can be:

- Identifiers -- references to fields, in which values vary for each
  record
- Constants -- fixed values which are constant for each record
- Functions -- operations which take inputs and return values

An expression can be built from combinations of these operands, joined
with operators. For example, an expression can be a calculation, such as
(**price** \* 1.5) or (**price** + **sales_tax**).

In an expression, enclose character data values in single quotation
marks. In the following expression the character literal B% is used as
the pattern for the LIKE clause:

- LastName LIKE 'B%'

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
| [Reserved Keywords](fareserved_keywords.htm){target="_self"}          |
|                                                                       |
| [Additional Examples](additional_examples.htm){target="_self"}        |
|                                                                       |
| [Expression Function                                                  |
| Packages](ExpressionFunctionPackagesNew_1.htm){target="_self"}        |
+-----------------------------------------------------------------------+
