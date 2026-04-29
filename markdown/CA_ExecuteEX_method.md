# Execute Method

### Description

The **Execute** method exports a catalog record from the catalog into
the specified location in the specified format. If a file with the same
name exists, it is over-written.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **ExportCatalogRecordService** object.

### Remarks

The **CatalogConnection** property must be set before calling this
method. The **Title** property must be set to specify the catalog record
that must be exported. The **OutputFileLocation** property must be set
to specify the location for the exported file. In case of an error, an
exception is raised.
