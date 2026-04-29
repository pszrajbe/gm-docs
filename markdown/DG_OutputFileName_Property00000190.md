# OutputFileName Property

### Description

The **OutputFileName** property specifies the root name
('*\<folder\>\\\<rootname\>*') for the output files to be created during
the export process (includes file path and file name but does not
include the extension). Multiple files are generated per feature class
or query ('\<*rootname\>\_pre.sql* ' --- DDL file, '\<*rootname\>.ctl* '
--- SQL\*Loader control file, '\<*rootname\>.dat*' --- SQL\*Loader data
file, and '\<*rootname\>\_post.sql* ' --- DML file).

### Syntax

object.**OutputFileName**

### Elements

**object**

Required. The **ExportToOracleObjectService** object.

### DataType

Read-Write String

### Remarks

This property is required.
