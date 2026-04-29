# GetAssociatedFeatures Method

### Description

The **GetAssociatedFeatures** method returns a list of features
associated through this role. The output can take one of three forms: a
**GRecordset** object, a safearray of features, or a safearray of keys.
The associations returned are the items in the associated feature class
which are associated to the parent feature of the association role.

### Syntax

object.**GetAssociatedFeatures(*lReturnType*)**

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
