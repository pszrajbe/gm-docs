# AggregationPipe Object

### Description

The pipe takes as input two recordsets and a variety of input field
names. The fields are used to determine which features from the detail
recordset are aggregated to which features from the input recordset. The
result is a new output recordset in which each output feature represents
an input feature to which has been added functional attributes created
by evaluating one or more expressions using values from the detail
recordset.

To perform spatially based aggregation, provide the name of the
appropriate geometry fields in the **InputGeometryFieldName** and
**DetailGeometryFieldName** properties. The coordinate system of the two
geometry fields must match.

To perform attribute based aggregation, include names of tabular
field(s) in the **InputJoinFieldNames** and **DetailJoinFieldNames**
properties.

To perform combination aggregation, include both a geometry field and
tabular field(s) in the various properties.

The output recordset has all input fields and one or more additional
fields defined by **FunctionalAttributes** collection.

### Remarks
