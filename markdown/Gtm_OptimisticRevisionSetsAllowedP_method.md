# OptimisticRevisionSetsAllowed Function

### Description

The **OptimisticRevisionSetsAllowed** function returns True if the
system setting is defined such that optimistic revision sets can be
created.

### Syntax

**GTM.OptimisticRevisionSetsAllowed( )**

### Return Value

***DataType***: BOOLEAN\
***Description***:

### Remarks

This function checks the Oracle Workspace Manager setting for
CR_WORKSPACE_MODE to determine if optimistic revision sets are allowed.
It makes use of the *dbms_wm.GetSystemParameter(\'CR_WORKSPACE_MODE\')*
function.
