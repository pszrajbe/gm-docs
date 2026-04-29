# ExportToSQLServerService Object

### Description

The **ExportToSQLServerService** object allows the export of feature
class geometry and attribute data from any read-write or read-only
warehouse connection to a set of ASCII files which can then be bulk
loaded into an SQL Server database using the SQL Server bulk loading
application (BCP). The service generates appropriate statements in the
output ASCII files for creating the necessary metadata required to use
the database with GeoMedia applications.

### Remarks

The **ExportToSQLServerService** object has the following limitations:

- Since SQL Server has a table row size limitation of 8060 bytes, the
  total record size of the input feature class recordset cannot exceed
  8060 bytes.
- No conflict detection/resolution between GDO table/field names and SQL
  Server reserved words is performed by this service.
