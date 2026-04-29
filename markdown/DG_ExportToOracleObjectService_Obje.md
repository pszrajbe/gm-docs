# ExportToOracleObjectService Object

### Description

The **ExportToOracleObjectService** object allows the export of feature
class geometry and attribute data from any read-write or read-only
warehouse connection to a set of ASCII files which can then be
bulk-loaded into an Oracle Object database using SQL\*Loader. The
service generates appropriate statements in the output ASCII files for
creating the necessary metadata to use the database with GeoMedia
applications.

### Remarks

The **ExportToOracleObjectService** object has the following
limitations:

- Coverage geometry is not exported. Text geometry is exported as
  oriented point geometry.
- Long binary attribute data is not exported. Memo attribute data is
  exported as varchar2 with a maximum length of 2000.
