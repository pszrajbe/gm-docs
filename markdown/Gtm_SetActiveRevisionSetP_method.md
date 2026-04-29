# SetActiveRevisionSet Procedure

### Description

The **SetActiveRevisionSet** procedure is used to set the active
revision set.

### Syntax

**GTM.SetActiveRevisionSet(*RevisionSetName*)**

### Elements

**RevisionSetName**

***I/O***: Input ***R/O***: Optional ***DataType***: VARCHAR2\
***Description***: Name of the revision set with which to associate
modifications.

### Remarks

Setting the active revision set defines the data exposed through the
feature view. If there is an active revision set, the view exposes the
data with a mixture of committed rows and modified rows associated with
the revision set. If there is no active revision set (active revision
set is LIVE), then the view exposes just the current committed data.

Calling the **SetActiveRevisionSet** procedure with no revision set name
sets the active revision set to LIVE.
