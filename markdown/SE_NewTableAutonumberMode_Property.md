# NewTableAutonumberMode Property

### Description

The **NewTableAutonumberMode** property controls the handling of
autonumber fields in the input recordset when creating a new table.

### Syntax

object.**NewTableAutonumberMode**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write enum type

### Remarks

This property value is used only in the case of creating a new feature
class (table); that is, when using *gmopmCreateNewTable* and
*gmopmNewOrAppend* (applicable to *New* only).

This property is optional, and the default value is
*gmntamPreserveValues*. The possible values are as follows:

- *gmntamPreserveDefinition* = 1 --- preserves the autonumber status of
  the field, but generates new data values for each record in the output
  table.
- *gmntamPreserveValues* = 2 --- preserves the data values in the field,
  but reverts the field definition to a simple *gdbLong*.
- *gmntamPreserveDefinitionAndValues* = 3 --- preserves both the
  autonumber status of the field and the data values in the field. This
  mode is not supported by all read/write data servers.
