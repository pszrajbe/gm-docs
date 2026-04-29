# TextEncoding Property

### Description

The **TextEncoding** property specifies the destination text encoding to
be used for the text field values. Valid values are:

- 0 - Non-Unicode (default user code page)

- 1 - UTF-8

- 2 - UTF-16

- 3 - UTF-16BE

### Syntax

object.**TextEncoding**

### Elements

**Object**

Required. The **ExportToShapeFileService** object.

### DataType

Read-Write Long

### Remarks

The default value is 0. Since all GDO text is encoded in Unicode, note
that data loss may occur with this option whenever a particular Unicode
character does not exist in the target code page.
