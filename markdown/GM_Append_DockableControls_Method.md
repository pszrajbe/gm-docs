# Append (DockableControls) Method

### Description

The **Append** method appends the **DockableControl** object to the
**DockableControls** collection. The **DockableControl** object must
have been created using the method provided by the **Application**. This
allows other clients to share access to the **DockableControl** object
(and thus, to the ActiveX control).

### Syntax

object.**Append(pDockableControl)**

### Elements

**object**

Required. The **DockableControls** object.

**pDockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: **DockableControl**
object\
***Description***: The **DockableControl** object created using the
**Application.NewDockableControl** method.

### Remarks
