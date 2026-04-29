# LinkPath Property

### Description

The **LinkPath** property is comprised of the Environment, Catalog,
Schema, and Table of the external database, separated by a \".\" (dot).
Example: \"USSampleData ...States,\" where USSampleData refers to the
environment (DSN) and States refers to the table name.

### Syntax

object.**LinkPath**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Variant (VT_BSTR)

### Remarks

This is required if the **AttributeExportMode** is set to
*gmExACADAttributesAsDatabaseLinks*. The export service does not
validate the **LinkPath** value. The specified value is ignored if the
**LinkPathName** refers to an existing link path of the output drawing
file (in append mode).

The default value is VT_NULL.
