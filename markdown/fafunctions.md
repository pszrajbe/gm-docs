###### Functions {#t182694 .heading6}

**Functional Attributes** provide the following types of functions to
perform special operations on your data:

- **Scalar** functions operate on a single value and then return a
  single value. Scalar functions can be used wherever an expression is
  valid.

  **1:1**  (1 record in, 1 record out)  Example:  Using the **Functional
  Attributes** command to calculate the X or Y coordinates of a point
  geometry feature class.

- **Aggregation** functions operate on a collection of values but return
  a single, summarizing value.

  **Many:1** (Many records in, 1 out)  Example:  Using the **Analytical
  Merge** command with CREATEPOLYGON to merge points to a polygon.

- **Expansion** functions operate on a single value (usually a geometry
  value) and then return multiple values.

  **1:Many** (1 record in, Many records out)  Example: Using the
  **Functional Attributes** command to calculate SEGMENTS of lines.

In general, **Aggregation** functions are most often used with the
**Analytical Merge** command and the **Aggregation** command.  The
**Functional Attributes** command normally uses only *Scalar* or
*Expansion* functions.

All functions delivered with GeoMedia and GeoMedia Professional have
unique names.  These functions are organized in the following
categories:

+-----------------------------------+-----------------------------------+
| - Date and Time                   | - Miscellaneous                   |
+-----------------------------------+-----------------------------------+
| - Geometry                        | - Statistical                     |
+-----------------------------------+-----------------------------------+
| - Logical                         | - Text                            |
+-----------------------------------+-----------------------------------+
| - Math & Trig                     | - View                            |
+-----------------------------------+-----------------------------------+

For more information, see the [Expression Function
Packages](ExpressionFunctionPackagesNew.htm "Expression Function Packages"){#h209259
.jumptemplate target="_self"} topic.

The **Functional Attribute** dialog box displays all registered
categories of functions.  There are at least the following selections:
 **All Functions**, **Most Commonly Used Functions**, **Operators**, and
**Constants**. If you select **All Functions** from the **Categories**
list, all available functions from all installed function packages are
displayed for selection in the **Functions** list.

The categories on the **Functional Attributes** dialog box simply
organize the functions by subject.  If you select **All Functions** from
the **Categories** list, all available functions are displayed for
selection in the **Functions** list.  If you select **Most Commonly Used
Functions**, the **Functions** list contains only those functions that
you have most recently and most frequently used.  The default content
consists of fourteen pre-selected functions; as you use this command,
the list adjusts to include your own commonly used functions.
 **Operators** and **Constants** display a list of operators and
constants, respectively.  Attributes that can be used as input
parameters for the functions are displayed in the **Attributes** list.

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
