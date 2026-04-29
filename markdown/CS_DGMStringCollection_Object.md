# DGMStringCollection Object

### Description

The **DGMStringCollection** object is a read-only collection of strings.
This collection is used by several objects to return lists of strings
which are appropriate for use in the objects' properties. For example,
the **DatumTransformation.ModelTypeStr** property uses a model type
presented as a string from a valid collection of model types. To provide
users with the list of valid model type strings, the
**DatumTransformation.ModelTypeStrings** property makes available a
**DGMStringCollection** object which contains the desired static list of
valid model type strings.

### Remarks
