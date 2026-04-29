# GAliasTable Property

### Description

The **GAliasTable** property returns the name of the GAlias table. The
metatable has two columns, *TableType* and *TableName*.

### Syntax

object.**GAliasTable**

### Elements

**object**

Required. The **GDatabase** object.

### DataType

Read-only String.

### Remarks

The **GAlias** table is a table in **GTableDefs** collection that lists
tablename and tabletype for metadata tables. These tables may include
the coordinate systems table or Geomedia's metadata tables, like the
feature table, geometry table, and so forth.

The GAlias table contains two columns, *TableType* and *TableName*.
There are three GDO table types. These types are *gdbCoordSystem*
(coordinate system), *gdbModifiedTables* (log of modified tables), and
*gdbModifications* (modification log).

The **GAliasTable** property returns the name of the table.
