# ConnectionString Property

### Description

The **ConnectionString** property sets the connection string of the
catalog. This property specifies the information needed to make a
connection to the catalog. A connection is made to the catalog using
this connection string. The **ConnectionString** value can be read using
this property.

### Syntax

object.**ConnectionString**

### Elements

**object**

Required. The **CatalogConnection** object.

### DataType

Read-Write BSTR

### Remarks

Required. No default value. The catalog can be an Access, SQL Server or
an Oracle database. In the case of Access, the **ConnectionString** is
for the Microsoft OLEDB provider for Microsoft jet. In the case of
Oracle or SQL Server, the **ConnectionString** is for the Microsoft
OLEDB provider for ODBC.

**Keywords of the ADO connection string:**

- Data Source: A String value (read-write) that specifies the name of
  the data source. Typically, this consists of the path and file name of
  the data source.
- DSN: Specifies the data source name in the case of ODBC.
- UID: Specifies the user name.
- PWD: Specifies the user password.

To connect to samples.mdb, for example, the connection string format is:

\"Data Source=X:\\Geomedia\\data\\Catalogs\\Samples.mdb\"

To connect to an smms_user1 user using the ODBC provider, the connection
string format is:

\"DSN=smms_user1;UID=SMMS_USER1;PWD=SMMS_USER1;\"
