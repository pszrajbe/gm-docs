# NewTableKeyMode Property

### Description

The **NewTableKeyMode** property specifies whether to preserve the
source key information or to create a new autonumber primary key field
in the target feature class.

### Syntax

object.**NewTableKeyMode**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write enum type

### Remarks

This property value is used only in creating a new feature class
(table); that is, when using *gmopmCreateNewTable* and
*gmopmNewOrAppend* (applicable to **New** only).

This property is optional, and the default value is *gmntkmNewKey*. The
possible values are as follows:

- *gmntkmPreserveKey* = 1 - preserves the name(s), data type(s), and
  value(s) of any key field(s) as far as possible, and retains them as
  the key in the new table.
- *gmntkmNewKey* = 2 - preserves the name(s), data type(s), and value(s)
  of any key field(s) as far as possible, but does *not* retain them as
  the key in the new table. Instead, an autonumber field is added to the
  new table and identified as the key.
