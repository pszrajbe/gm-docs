# SetActiveRevisionSet Method

### Description

The **SetActiveRevisionSet** method establishes the revision set with
which to associate write operations.

### Syntax

object.**SetActiveRevisionSet(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set with which to associate
write operations.

### Remarks

The **SetActiveRevisionSet** and **SetActiveDate** method calls produce
mutually exclusive states in a GTM session. Calling either will clear
the value set by the other call. In order to return to the previous
state, the previous call must be re-invoked.

Setting the active revision set defines the data exposed through the
feature view. If there is an active revision set, the view exposes the
data with a mixture of committed rows and modified rows associated with
the revision set. If there is no active revision set (the active
revision set is LIVE), the view exposes just the current committed data.

Calling the **SetActiveRevisionSet** method with an empty string sets
the active revision set to LIVE.
