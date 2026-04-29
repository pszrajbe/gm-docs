# FunctionalAttributesPipe Object

### Description

The FunctionalAttributesPipe takes as input a single input recordset.
The result is a new output recordset enriched by new evaluated
FunctionalAttributes. Each functional attribute definition may come in
one of two flavors:

- Single output value. For example, the sum of two numbers.
- Multiple output values. For example, the decomposition of a single
  polyline into multiple points, or the decomposition of a single text
  string into multiple single-character text strings.

**Simple Evaluation**

If only single-output-value functional attributes are involved, then the
number of records output will match the number of records input.

**Expansional Evaluation**

If one or more multiple-output-values functional attributes are
involved, then the number of records output will exceed the number of
records input. The values of all input attributes, as well as the values
of any corresponding single-output-value functional attributes in the
collection, will be repeated for each output record corresponding to the
input record.

If more than one multiple-output-values functional attributes is
involved, as a general rule they should output the same number of values
for any given input record. The total number of output records for the
input record is determined by the functional attribute which returns the
largest number of values (M). Functional attributes which produce fewer
values (N) than this maximum will have null values output for the final
(M-N) output records.

### Remarks
