# BeforeAssociate Event

### Description

The **BeforeAssociate** event is raised to indicate that the source
feature is being associated to the specified *FeatureToAssociate* using
the specified *AssociationRole*.

### Syntax

object\_**BeforeAssociate(*AssociationRole, FeatureToAssociate,
Cancel*)**

### Elements

**object**

Required. The **CustomAssociateAdvisor** object

**AssociationRole**

***I/O:*** Input ***R/O:*** Required ***DataType:***
**GAssociationRole**\
***Description:*** The association role used to associate the features.

**FeatureToAssociate**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description:*** The target feature that is to be associated.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the associating of the features using the specified
association role.

### Remarks
