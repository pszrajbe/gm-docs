# OptimisticRevisionSetsAllowed Method

### Description

The **OptimisticRevisionSetsAllowed** method returns True if the system
setting is defined such that optimistic revision sets can be created.

### Syntax

object.**OptimisticRevisionSetsAllowed( )**

### Elements

**object**

Required. The **Transaction** object.

### Return Value

***DataType***: Boolean\
***Description:***

### Remarks

This method checks the Oracle Workspace Manager setting for
CR_WORKSPACES to determine if optimistic revision sets are allowed. The
setting must be set to DBMS_OPTIMISTIC_LOCKING.
