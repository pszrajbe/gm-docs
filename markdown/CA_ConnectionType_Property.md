# ConnectionType Property

### Description

The **ConnectionType** property gets the Type of the Catalog.

### Syntax

object.**ConnectionType**

### Elements

**object**

Required. The **CatalogConnection** object.

### DataType

Read-Only *CatalogType*

### Remarks

CatalogType is an enum that specifies the Type of the catalog.

- *gmccTypeAccess* = 0 //Access catalog
- *gmccTypeODBC* = 1 //ODBC catalog

The value of this property is extracted from the **ConnectionString**
property and is only available when **ConnectionString** is set to a
valid value.
