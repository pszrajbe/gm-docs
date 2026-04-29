# Mode Property

### Description

The **Mode** property can be used to set the Mode of the catalog
connection. A connection is made to the catalog in the specified mode.
The Mode value can be read using this property.

### Syntax

object.**Mode**

### Elements

**object**

Required. The **CatalogConnection** object.

### DataType

Read-Write *CatalogMode*

### Remarks

*CatalogMode* is an enum that specifies the Mode of the connection.

- ReadOnly - *gmccModeReadOnly* = 0
- Read-Write - *gmccModeReadWrite* = 1

This property is not required. Default is *gmccModeReadWrite*. If the
catalog cannot be opened in the indicated mode, the **Connect** method
throws an error. *CatalogMode* remains as it is when the connection is
closed.
