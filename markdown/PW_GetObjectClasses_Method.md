# GetObjectClasses Method

### Description

The **GetObjectClasses** method returns an array of object types. The
*bstrObjectTypeName* parameter represents one of the object type names.
If the *bstrObjectTypeName* parameter is not supplied, all objects that
are registered are returned. The set of available type names currently
supported are:

- **[ObjectTypeName]{.underline}**\
  EventHandler\
  RuleClass\
  AssociationRoleClass\
  PickList\
  OperationClass\
  AttributeClass\
  FeatureClass\
  FeatureModel\

### Syntax

object.**GetObjectClasses(*bstrObjectTypeName*)**

### Elements

**object**

Required. The **GPersistMgr** interface.

**bstrObjectTypeName**

***I/O***: Input ***R/O***: Optional ***DataType***: String\
***Description***:

### Return Value

***DataType***: Variant\
***Description***:

### Remarks

The variant returned is a two-dimensional array where the first
dimension corresponds to the rows returned, and the second dimension
corresponds to three columns. The first column corresponds to the ProgID
of the object. The second column corresponds to the ObjectClassName of
the object. The third column corresponds to the ObjectClassDescription
of the object.
