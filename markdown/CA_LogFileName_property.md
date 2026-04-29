# LogFileName Property

### Description

The **LogFileName** property specifies the fully qualified name of a
file. The purpose of this property is to set the custom location and
name of the log file for logging the import status. The object writes
the log information into this file.

### Syntax

object.**LogFileName**

### Elements

**object**

Required. The **ImportCatalogRecordService** object.

### DataType

Read-Write String

### Remarks

This property is optional, and defaults to NULL. If the **LogFileName**
is not set and the property is read by the client before executing the
import, the value of NULL is returned. If the **LogFileName**property is
not set and the property is read after **Execute** is performed, the
default file name set by the service is returned.
