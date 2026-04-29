# Execute Method

### Description

The **Execute** method creates a new record in the Catalog.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **CreateCatalogRecordService** object.

### Remarks

Before calling this method, the **CatalogConnection** property and the
**TargetTitle** property must be set.

If the **SourceTitle** property is set, the method copies the
information from the **SourceTitle** record to the new **TargetTitle**
record. If the **Sections** property is set, the method copies the
information as per the value set in this property; otherwise, it copies
the entire information from the **SourceTitle** record to the new
**TargetTitle** record.
