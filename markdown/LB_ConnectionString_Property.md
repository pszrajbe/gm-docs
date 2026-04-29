# ConnectionString Property

### Description

The **ConnectionString** property specifies the information used to
establish a connection to a data source.

### Syntax

object.**ConnectionString**

### Elements

**object**

Required. The **LibraryConnection** object.

### DataType

Read-write String

### Remarks

This is a required property.

The **ConnectionString** string contains a series of name-value pairs
with semicolons acting as the delimiters.

The following arguments are allowed in the **ConnectionString**:

- TYPE - The type of the data store. The only valid value is GDO since
  that is the only storage format supported.
- PROGID - The ProgID of a particular **GDatabase** implementation. The
  ProgID of any read-write GDO server is allowed.
- LOCATION - The path or filename of a GDO **GDatabase** object.
- SOURCE - The actual data source information.

Notes:

- The LOCATION keyword value corresponds to the *Name* argument of
  **GDatabase.OpenDatabase**. For Oracle databases, this value specifies
  the name of the schema to which to connect.
- The SOURCE keyword corresponds to the *SourceString* argument of
  **GDatabase.OpenDatabase**.
- If a source string contains multiple name-value pairs (for example,
  SQL Server), it is recommended that the source string be placed in
  single quotes. If not, put the source string at the end of the
  connection string.

Examples:

**Access**:\

ConnectionString =
\"TYPE=GDO;PROGID=Access.GDatabase;LOCATION=C:/GeoWorkspaces/Libraries/GWMLib.mdb\"

**GeoPackage**:\

ConnectionString =
\"TYPE=GDO;PROGID=GeoPackageRW.GDatabase;LOCATION=C:/GeoWorkspaces/Libraries/GWMLib.gpkg\"

**Oracle**:\

ConnectionString =
\"TYPE=GDO;PROGID=ORACLEORW.GDatabase;LOCATION=dev1@geodata;SOURCE=dev1/dev1@geodata\"

**SQL with Windows Authentication**:\

ConnectionString
=\"TYPE=GDO;PROGID=SQLServerRW.GDatabase;LOCATION=myLib@myServer;SOURCE=Data
Source=myServer;Initial Catalog=myLib;Trusted_Connection=Yes;\"

**SQL with SQL Server Authentication**:\

ConnectionString
=\"TYPE=GDO;PROGID=SQLServerRW.GDatabase;LOCATION=myLib@myServer;SOURCE=Data
Source=myServer;Initial Catalog=myLib;User ID=sa;Password=sa123;\"
