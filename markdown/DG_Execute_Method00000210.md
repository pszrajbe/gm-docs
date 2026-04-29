# Execute Method

### Description

The **Execute** method exports the attributes and geometry of the input
recordset to the following target output files:

- *Metadata.sql*: contains all of the GM metadata and SQL Server data
  server metadata DDL statements.
- *\<featureclassname\>\_pre.sql*: contains the DDL statements for the
  input feature class recordset.
- *\<featureclassname\>.dat*: contains the attribute and base table
  geometry data.
- *\<featureclassname\>\_post.sql*: contains insert statements for
  inserting records into the GM metadata tables and the SQL Server data
  server metadata tables.

The service can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes the export of
the current record being processed and generates all of the output files
before it stops execution.

**Note**: If an empty input recordset is specified, the service does not
raise an error. It creates only *\_pre.sql* and *\_post.sql* files that
contain the DDL and DML statements. The data (.*dat*) file is not
generated in this case.

### Syntax

object.**Execute( )**

### Elements

**object**

Required. The **ExportToSQLServerService** object.

### Return Value

***DataType***: void

### Remarks
