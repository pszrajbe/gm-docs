# BeforeDisassociate Event

### Description

The **BeforeDisassociate** event is raised to indicate that the
specified feature is being disassociated from the source feature using
the specified association role.

### Syntax

object\_**BeforeDisassociate(*AssociationRole, Feature, Cancel*)**

### Elements

**object**

Required. The **CustomDisassociateAdvisor** object

**AssociationRole**

***I/O:*** Input ***R/O:*** Required ***DataType:***
**GAssociationRole**\
***Description:*** The association role used to disassociate the
specified feature from the source feature.

**Feature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description:*** The target feature that is being disassociated.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the disassociating of the specified feature from the source
feature using the specified association role.

### Remarks
