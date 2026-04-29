###### Identifiers {#t183051 .heading6}

An identifier is a symbol that represents the name of a field or a
constant. Each field name can be distinguished from another by using its
name and group name. For details on constants, see the
[Constants](faconstants.htm "Constants"){#h182685 .jumptemplate
target="_self"} section.

The underlaying pipe, service, or other object defines the name of a
group. The FunctionalAttributes collection does not require definition
of the group name, although it is recommended.

For example, MergePipe will use a group name of "Input" for all fields
from the InputRecordset. AggregationPipe will use "Input" for the
InputRecordset and "Detail" for the DetailRecordset.

If an identifier is unambiguous, it is not necessary to provide the
group name. If an identifier is ambiguous, prefix the identifier name
with the group name and separate with a period.

The following is an example of using the scope operator for two
identifiers in expression:

IF(Count(Detail.Salary)\<\>0, SUM(Detail.Salary), Input.Salary)

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Functions](183109.htm){target="_self"}                               |
|                                                                       |
| [Expression Functions](expression_functions.htm){target="_self"}      |
|                                                                       |
| [Data Types](fadata_types.htm){target="_self"}                        |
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
