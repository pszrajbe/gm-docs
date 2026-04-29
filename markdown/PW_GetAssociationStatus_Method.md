# GetAssociationStatus Method

### Description

The **GetAssociationStatus** method determines if another feature can be
associated in this Association Role. The association will only check to
see if an association already exists and if the features on which the
association role is built are related.

### Syntax

object.**GetAssociationStatus(*objGFeature*)**

### Elements

**object**

Required. The **GAssociationRole** interface.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: Feature that is questioned.

### Return Value

***DataType***:
[AssociationStatusConstants](PW_AssociationStatusConstants.htm)\
***Description***: Returns constant as to whether it can be associated
to something and if not, why.

### Remarks
