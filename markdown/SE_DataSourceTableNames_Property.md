# DataSourceTableNames Property

### Description

The **DataSourceTableNames** property returns the names of all tables in
the external data source. This is useful for the programmer to obtain
list of candidates for the **DataSourceTableName** property. The value
of this property depends on the data source as follows:

- For a text file, a null variant is returned.
- For an Excel spreadsheet, this is the names of all worksheets within
  the spreadsheet.
- For a RDBMS, this is the name of all tables in the external database.

### Syntax

object.**DataSourceTableNames**

### Elements

**object**

Required. The **AttachTableService** object.

### DataType

Read-only Variant

### Remarks

The **DataSourceType** must be set before accessing this property.

For all types except ODBC, the **DataSource** property must also be set.
For ODBC, an unspecified **DataSource** poeprty invokes dialog box(es)
for selecting a data source or to determine a password.

The list of names returned is a variant containing an array of strings.
In the case that no tables are found, the return value is a null
variant. The returned array is 1-based.
