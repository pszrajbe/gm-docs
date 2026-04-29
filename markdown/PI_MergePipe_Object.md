# MergePipe Object

### Description

The **MergePipe** takes as input a recordset and an array of field
names. The fields are used to determine which features are merged. The
result is a new output recordset in which each output feature represents
the merging of one or more input features. The output recordset has an
optional status field and one or more additional fields defined by
**FunctionalAttributes** collection. This last set often includes a
functional attribute which merges geometries.

There is a logical "and" between the fields on which the merging is to
occur. In other words, for two features to be merged, they must "match"
on all fields. For tabular fields, this means that the values must be
equal. For geometry fields, this means that the geometries must touch
(in any way). Only a single geometry field may be included in the
**MergeFieldNames** list.

Null values are considered not equal to one another whether they are
tabular fields or geometry fields. Features with null values for any
fields listed in the **MergeFieldNames** property will never be merged
with other features.

To perform spatially based merging, include only the name of the
appropriate geometry field in the **MergeFieldNames** property. To
perform attribute-based merging, include only tabular field(s) in the
**MergeFieldNames** property. To perform combination merging, include
both a geometry field and a tabular field(s) in the **MergeFieldNames**
property.

### Remarks
