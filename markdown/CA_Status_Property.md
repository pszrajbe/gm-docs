# Status Property

### Description

The **Status** property specifies the status of the
**CatalogConnection**.

### Syntax

object.**Mode**

### Elements

**object**

Required. The **CatalogConnection** object.

### DataType

Read-Only *CatalogStatus*

### Remarks

*CatalogStatus* is an enum that specifies the status of the connection.

- *gmccStatusClosed* = 0 - Connection status is closed.
- *gmccStatusOpen* = 1 - Connection status is open.
