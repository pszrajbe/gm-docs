# GetRevisionSetID Function

### Description

The **GetRevisionSetID** function gets the revision set ID associated
with the input revision set name.

### Syntax

**GTM.GetRevisionSetID(*RevisionSetName*)**

### Elements

**RevisonSetName**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Name corresponding to the revision set.

### Return Value

***DataType***: INTEGER\
***Description***: The ID of the revision set.

### Remarks

The **GetRevisionSetID** function searches the open revision sets and
returns the ID of the revision set if one is found.
