# JoinFieldNames Property

### Description

The **JoinFieldNames** property is a two dimensional array in which the
first column specifies field names from the left recordset, and the
second column specifies field names from the right recordset. The first
dimension is the column and the second dimension is the individual
fields. The following data types can be joined: gdbBoolean, gdbByte,
gdbInteger, gdbLong, gdbCurrency, gdbSingle, gdbDouble, gdbDate, and
gdbText.

The following data type combinations can be joined:

![](equijoin_1.gif){vspace="0" hspace="0" border="0"}

### Syntax

object.**JoinFieldNames**

### Elements

**object**

Required. The **EquijoinPipe** object.

### DataType

Read-Write SafeArray

### Remarks

It is also possible to join various integer and floating point data
types against each other.
