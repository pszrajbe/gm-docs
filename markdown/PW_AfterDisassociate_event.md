# AfterDisassociate Event

### Description

The **AfterDisassociate** event is raised to indicate whether or not the
process of disassociating the specified feature from the source feature
using the specified association role was performed. If the process was
performed, it does not necessarily mean that the features were
disassociated.

### Syntax

object\_**AfterDisassociate(*Canceled, Disassociated, AssociationRole,
Feature*)**

### Elements

**object**

Required. The **CustomDisassociateAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the process of
disassociating the specified feature from the source feature using the
specified association role was canceled.

**Disassociated**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is false, this argument
indicates whether the source feature was disassociated from the
specified target feature using the specified association role.

**AssociationRole**

***I/O:*** Input ***R/O:*** Required ***DataType:***
**GAssociationRole**\
***Description:*** If the *Canceled* argument is False and the
*Disassociated* argument is True, this argument is the association role
used to disassociate the specified feature from the source feature.

**Feature**

***I/O:*** Input ***R/O:*** Required ***DataType:*** **GFeature**\
***Description:*** If the *Canceled* argument is False and the
*Disassociated* argument is True, this argument is the feature that was
disassociated.

### Remarks
