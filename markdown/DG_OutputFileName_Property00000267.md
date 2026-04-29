# OutputFileName Property

### Description

The **OutputFileName** property specifies the root name for the output
files to be created during the export process (includes the file path
and file name, but does not include the file extension). Using this root
name, the following output file names are generated per feature class or
query:

\<OutputFileName\>.mif

\<OutputFileName\>.mid

### Syntax

object.**OutputFileName**

### Elements

**object**

Required. The **ExportToMapInfoService** object.

### DataType

Read-Write String

### Remarks

This is a required property.
