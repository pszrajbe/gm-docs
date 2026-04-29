# DataSourceTableName Property

### Description

The **DataSourceTableName** property specifies the name of the table in
the external data source. The value of this property depends on the data
source as follows:

- For a text file, this is the name of the file without the drive/path
  information.
- For an Excel spreadsheet, this is the name of a worksheet within the
  spreadsheet, a range of cells within a worksheet, or a named range.
- For a RDBMS, this is the name of the database table. No validation
  occurs during the setting of property but rather during the
  **Execute** method.

### Syntax

object.**DataSourceTableName**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-Write String

### Remarks
