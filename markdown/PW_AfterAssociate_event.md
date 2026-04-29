# AfterAssociate Event

### Description

The **AfterAssociate** is raised to indicate whether or not the process
of associating the source feature to the specified target feature using
the specified association role was performed. If the process was
performed, it does not necessarily mean that the features were
associated.

### Syntax

object\_**AfterAssociate(*Canceled, Associated, AssociationRole,
Feature*)**

### Elements

**object**

Required. The **CustomAssociateAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType***: Boolean\
***Description:*** Indicates whether or not the process of association
of the source feature to the target feature using the specified
association role was canceled.

**Associated**

***I/O***:Input ***R/O***: Required ***DataType***: Boolean\
***Description:*** If the *Canceled* argument is false, this argument
indicates if the source feature was associated to the target feature
using the specified association role.

**AssociationRole**

***I/O***: Input ***R/O***: Required ***DataType***: GAssociationRole\
***Description:*** If the *Canceled* argument is false and the
*Associated* argument is true, this argument is the association role
used to associate the features.

**Feature**

***I/O***: Input ***R/O***: Required ***DataType***: GFeature\
***Description:*** If the *Canceled* argument is false and the
*Associated* argument is true, this argument is the target feature that
was associated.

### Remarks
