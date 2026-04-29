# DataSource Property

### Description

The **DataSource** property specifies additional arguments needed by the
ODBC or ISAM driver to attach to the data source. This is the
information that accesses the data source \"tables\".

- For a text file or an Xbase database, this is the drive/path
  information.
- For an Excel worksheet, this is the drive/path/filename information.
- For an ODBC driver, this is the data source name, the user id, the
  password, the database name, and any other parameters needed to
  establish the connection to the ODBC database. It may be left blank.

### Syntax

object.**DataSource**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-Write String

### Remarks

For an existing attached table, only the DataSource information can be
modified. That is, the directory is relocated or the file is renamed.
This can be accomplished by using the **ExtendedPropertySet** extensions
on the **GTableDef** object. To do this

1.  Update the value of the \"Connect\" extension with the new
    DataSource information.
2.  Set the value of the \"RefreshLink\" extension to \"True\" to cause
    the attachment to be updated. The update logic is similar to the
    **Execute** method logic.
