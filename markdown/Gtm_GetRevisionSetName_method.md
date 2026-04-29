# GetRevisionSetName Function

### Description

The **GetRevisionSetName** function gets the name of a revision set
based on the revision set ID that is passed into the function.

### Syntax

**GTM.GetRevisionSetName(*RevisionSetID*)**

### Elements

**RevisionSetID**

***I/O***: Input ***R/O***: Required ***DataType***: INTEGER\
***Description***: Unique ID associated with a particular revision set.
This ID is assigned when a revision set is created using the
**CreateRevisionSet** function.

### Return Value

***DataType***: VARCHAR2\
***Description***:

### Remarks

The **GetRevisionSetName** function searches the open revision sets and
returns the associated name based on the input revision set ID if one is
found.
