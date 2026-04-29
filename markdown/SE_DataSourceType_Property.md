# DataSourceType Property

### Description

The **DataSourceType** property explicitly specifies the type and
version of the external data source where the source table is located.
The **DataSourceType** is specified by setting this property to a
constant name or value. The default value for this property is
*gmatsODBC.*

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**DataSourceType**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-Write Long

### Remarks

Starting with GeoMedia 4.0, the constants *gmatsFoxPro20*,
*gmatsFoxPro25*, and *gmatsFoxPro26* are no longer supported. The
**AttachTableService** has been updated to DAO 3.6 which in turn uses
the Microsoft® Jet 4.0 database engine which no longer offers a Visual
FoxPro ISAM driver.
