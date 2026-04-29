# Add (ToolBarButton) Method

### Description

The **Add** method creates a **ToolBarButton** object and adds it to the
**ToolBarButtons** collection. Optionally, a position within the
collection may be specified at which to insert the **ToolBarButton**
object. This position can be before or after a specified location within
the collection. A before index or an after index, but not both, must be
specified.

### Syntax

object.**Add(*nCommandID*, *vBeforeIndex*, *vAfterIndex*)**

### Elements

**object**

Required. The **ToolBarButtons** object.

**nCommandID**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The identifier of the command for which to add a
**ToolBarButton** to the collection. If this value is 0, a
**ToolBarButton** representing a separator (space between buttons) is
added to the **ToolBarButtons** collection.

**vBeforeIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: Long\
***Description***: The index in the **ToolBarButtons** collection before
which to insert the new **ToolBarButton** object.

**vAfterIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: Long\
***Description***: The index in the **ToolBarButtons** collection after
which to insert the new **ToolBarButton** object.

### Remarks
