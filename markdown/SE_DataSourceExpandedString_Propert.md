# DataSourceExpandedString Property

### Description

The **DataSourceExpandedString** property specifies the fully qualified
connect string after the service connects to the data source. The
expanded string contains any password provided when connecting to the
data source.

### Syntax

object.**DataSourceExpandedString**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-only String

### Remarks

This property is needed by users of the service to know about the data
source if the dialog was used to select a data source. It can be
referenced after accessing **DataSourceTableNames** property or calling
**Execute** method with incomplete or missing value for **DataSource**
property.
