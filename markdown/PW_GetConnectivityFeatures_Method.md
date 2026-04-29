# GetConnectivityFeatures Method

### Description

The **GetConnectivityFeatures** method returns a list of features
associated through this role. The output can take one of three forms: a
**GRecordset** object, a safearray of features, or a safearray of keys.
The set of features returned is the list of matching features in the
connectivity table. If no connectivity table exists, the method returns
a variant of type VT_EMPTY and succeeds.

### Syntax

object.**GetConnectivityFeatures(*lReturnType*)**

### Elements

**object**

Required. The **GAssociationRole** interface.

**lReturnType**

***I/O***: Input ***R/O***: Required ***DataType***:
[AssociationRoleReturnTypeConstants](PW_AssociationRoleReturnTypeConstants.htm)\
***Description***: Specifies the type of data to return.

### Return Value

***DataType***: Variant\
***Description***: Returned recordset, safearray of features, or
safearray of keys.

### Remarks
