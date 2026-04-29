# VersionUpgrade Event

### Description

The **VersionUpgrade** event notifies listeners of the version
compatibility status of the library being connected. This event is
raised only if the library is being opened in read-write mode and the
schema version supported by the software is backward compatible with the
library schema. Client intervention is required for this case; if an
event handler is not provided, the **Connect** method fails.

### Syntax

object\_**VersionUpgrade(*UpgradeMode*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**UpgradeMode**

***I/O***: Input/Output ***R/O***: Required ***DataType***:
*gmlcSchemaUpgradeConstants*\
***Description***: See the Remarks for the possible values.

### Remarks

The possible values for **UpgradeMode** are:

- *gmlcCancel*: Do not connect to the library; hence the library
  connection is in a closed state.
- *gmlcOpenReadOnly*: Open the library in read-only mode without
  upgrading the schema.
- *gmlcOpenReadWrite*: Open the library in read-write mode while
  upgrading the schema as required.
