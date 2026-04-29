# OutputLogFileName Property

### Description

The **OutputLogFileName** property specifies the path of the log file to
which the log information is written by this service.

### Syntax

object.**OutputLogFileName**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write String

### Remarks

This is an optional property, and it has no default value. This file
name is used to create a log file if such a file does not exist. If a
log file already exists, the service appends log information to it. If a
valid value is not set on this property, or if the referenced file is
read-only, the service does not output any log information.
