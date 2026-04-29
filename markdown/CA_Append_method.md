# Append Method

### Description

The **Append** method appends the given **CatalogConnection** object at
the end of the **CatalogConnections** collection object.

### Syntax

object.**Append(*pCatalogConnection*)**

### Elements

**object**

Required. The **CatalogConnections** object.

**pCatalogConnection**

***I/O***: Input ***R/O***: Required ***DataType***:
ICatalogConnection\*\
***Description***: The **CatalogConnection** object to be appended.

### Remarks

The CatalogConnection object being appended must be created and defined
before the **Append** method is used. Therefore, before the
**CatalogConnection** object is appended to the collection, it must have
a name. The act of appending a **CatalogConnection** to the collection
tests for name uniqueness within the collection. If the name is not
unique, the append fails.
