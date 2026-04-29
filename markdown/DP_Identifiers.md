# Identifiers

An identifier is a symbol that represents the name of field or a
constant. Each field name can be distinguished from another by using its
name and group name. For details on constants, see the Constants
section.

The underlaying pipe, service, or other object defines the name of a
group. The **FunctionalAttributes** collection does not require
definition of the group name, although is recommended.

For example, **MergePipe** will use a group name of "Input" for all
fields from the InputRecordset. **AggregationPipe** will use "Input" for
the InputRecordset and "Detail" for the DetailRecordset.

If an identifier is unambiguous, it is not necessary to provide the
group name. If an identifier is ambiguous, prefix the identifier name
with the group name and separate with a period.

An example of using the scope operator for two identifiers in an
expression:

IF(Count(Detail.Salary) \<\> 0, SUM(Detail.Salary), Input.Salary)
