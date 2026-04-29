# FeatureValidationPipe Object

### Description

The **FeatureValidationPipe** validates features from the Advanced
Feature Model. The recordset produced by this pipe filters out records
based on whether or not they are valid. When reporting invalid records,
the reason for the invalidity of the record is also provided. This pipe
takes as input one recordset which supports the FeatureClass extension.
The input recordset is used as a building block for the output
recordset. All fields on the input recordset get carried to the output
recordset, with the possible addition of an output status field. The
result is an output recordset that contains a subset of the original
input recordset\'s records.

### Remarks
