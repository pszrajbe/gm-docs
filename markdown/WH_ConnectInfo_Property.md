# ConnectInfo Property

### Description

The **ConnectInfo** property sets or gets additional information about
the connection. This information is specific to each
**Connection**.**Type** (each type of **GDatabase**). It is
user-specified and can only be set while the connection is closed.

**Note**: All parameters names and values are case-insensitive with the
exceptions of the *featurename* and *crs* values for the
WFSFeatureClassCRStoCSF option (they must match the names coming from
the GetCapabilities document).

  ---------------------------------- -------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Data server**                    **ConnectInfo property meaning**             **Comments**
  Access (Read-Write)                Optional DAO source string                   If set, this must be a valid source string recognizable by DAO.
  Access (Read-Only)                 Optional DAO source string                   If set, this must be a valid source string recognizable by DAO.
  ArcView                            Optional INI file location                   Syntax: \"INI=\<full path to INI file\>\"
  CAD                                Not used                                       ---
  Excel                              Not used                                       ---
  File Geodatabase (Read-Only)       Optional connection parameters               Syntax: \"FOLDER=\<full path to File Geodatabase folder\>;INI=\<full path to INI file\>\"
  File Geodatabase (Read-Write)      Optional connection parameters               Syntax: \"FOLDER=\<full path to File Geodatabase folder\>;COMMITSTROKEDDATA=;LOSEMVALUE=;INI=\<full path to INI file\>\". The COMMITSTROKEDDATA keyword is optional (by default, it is False). The LOSEMVALUE keyword is optional (by default, it is False). The INI keyword is optional.
  G/Technology                       Valid source string                          Syntax: \"FileUNCPath=\<folder containing FileUNCPaths.xml\>;ConfigurationName=\<selected configuration\>;INI=\<warehouse configuration file\>;ADOConnectionParameters=\"Provider=OraOLEDB.Oracle;Data Source=\<host\>;User Id=\<user name\>;Password=\<password\>;PLSQLRSet=1;\[OSAuthent=1;\]\"\"
  GeoMedia SmartStore                GeoMedia SmartStore connection string        Syntax: \"DDCLOCATION=file \| folder; CSF=csffile\". See \"Additional Notes\" below.
  GeoPackage (Read-Write)            Not used                                       ---
  GML                                Optional connection parameters               Syntax: "NO_FC_CSFFOUND=\<ACCEPT/SKIP/FAIL\>; EPSGCode=\<EPSG code\> \| CoordinateSystemFile=\<full path to CSF file\>; SWAPPROJCOORDS=\<TRUE/FALSE\>; SWAPGEOCOORDS=\<TRUE/FALSE\>; IgnoreSchema=\<TRUE/FALSE\> \| SchemaFile=\<full path to XSD file\>; InMemoryMaxFileSize=\<number\>; NumberOfThreads=\<number\>". See \"Additional Notes\" below.
  I/CAD MAP                          Valid source string.                         Syntax: \"DATA=\<full path to MAP file\>\[;CSF=\<full path to CSF file\>\]\[;INI=\<full path to INI file\>\]\". See \"Additional Notes\" below for an example.
  KML                                Valid source string.                         Syntax: \"DATA=\<KML file on disk or URL pointing to a KML file\>\[;INI=\<full path to INI file\>\]\".
  MapInfo                            Optional INI file location                   Syntax: \"INI=\<full path to INI file\>\"
  Object Space                       Optional Object Space connection string      Syntax: \"DataDictionary=\<Data Dictionary name\>\|CodeNumber=\<True or False\>\|Flatten=\<True or False\>\|DecDeg=\<True or False\>\|CellName=\<True or False\>\|ClassName=\<True or False\>\|TableLength=\<Table Length\>\".
  ODBC Tabular (Read-Only)           ADO Connection Parameters                    A valid ODBC connection string.
  Oracle Object LTT (Read-Write)\*   Oracle connect string                        A valid connect string for an Oracle database. It is generally of the form \'schema_name/schema_password@database_servicename.\'
  Oracle Object Model (Read-Only)    Oracle connect string                        A valid connect string for an Oracle database. It is generally of the form \'schema_name/schema_password@database_servicename.\'
  Oracle Object Model (Read-Write)   Oracle connect string                        A valid connect string for an Oracle database. It is generally of the form \'schema_name/schema_password@database_servicename.\'
  PostGIS (Read-Write)               PostGIS connect string                       Syntax: \"host=\<host name\> dbname=\<db name\> user=\<user name\> password=\<password\> port=\<port\>\".
  SQL Server (Read-Only)             ADO Connection Parameters                    Must be a valid ADO connection string for the OLEDB Provider for SQL Server (sqloledb.dll), except that you may not specify the provider (\"Provider=\<providerClassName\>;\"). Syntax for SQL Server authentication: \"\[Server=\<serverName\>;\]Database=\<databaseName\>;\[UID=\<userName\>;\[PWD=\<password\>;\] \| Trusted_Connection=yes;\]\". Syntax for Windows authentication: \"Data Source=\<serverName\>;Initial Catalog=\<databaseName\>;Trusted_Connection=yes\". See \"Additional Notes\" below.
  SQL Server (Read-Write)            ADO Connection Parameters                    Must be a valid ADO connection string for the OLEDB Provider for SQL Server (sqloledb.dll), except that you may not specify the provider (\"Provider=\<providerClassName\>;\"). Syntax for SQL Server authentication: \"\[Server=\<serverName\>;\]Database=\<databaseName\>;\[UID=\<userName\>;\[PWD=\<password\>;\] \| Trusted_Connection=yes;\]\". Syntax for Windows authentication: \"Data Source=\<serverName\>;Initial Catalog=\<databaseName\>;Trusted_Connection=yes\". See \"Additional Notes\" below.
  SQL Server Spatial (Read-Write)    ADO connection parameters                    Must be a valid ADO connection string for the OLEDB Provider for SQL Server (sqloledb.dll), except that you may not specify the provider (\"Provider=\<providerClassName\>;\"). Syntax for SQL Server authentication: \"\[Server=\<serverName\>;\]Database=\<databaseName\>;\[UID=\<userName\>;\[PWD=\<password\>;\] \| Trusted_Connection=yes;\]\". Syntax for Windows authentication: \"Data Source=\<serverName\>;Initial Catalog=\<databaseName\>;Trusted_Connection=yes\". See \"Additional Notes\" below.
  Text File                          Text File connection string                  Syntax: \"DATA=\<filename\>; FORMAT=\<.tfd filename\> \[; CSF=\<filename\>\].\" See \"Additional Notes\" below.
  VPF                                Optional VPF connection string               Syntax: \"DATA=\<VPF library directory\>;CSF=\<Coordinate System file name\>;CODELIST=\<BOTH or VALUE\>;JOINRAT=\<TRUE or FALSE\>\".
  WCS                                Valid source string (only URI is required)   \"\[NOCSFFOUND=\<ACCEPT/SKIP/FAIL\>;\]URI=\<uri of the wcs\>\[;USERNAME=\<username\>\]\[;PASSWORD=\<password\>\]\[;INI=\<fullpath and filename\>\]\". See Additional Notes below.
  WFS                                Optional connection parameters               Syntax: "SWAPPROJCOORDS=\<TRUE/FALSE\>; SWAPGEOCOORDS=\<TRUE/FALSE\>; USERNAME=\<user name\>; PASSWORD=\<password\>; WFSFeatureClassCRStoCSF=\<repeating comma-delimited sequence in form 'featurename,crs,csffile'...\>; MaxFeatures=\<number\>; NumberOfThreads=\<number\>; HTTPRequestTimeout=\<number\>; WFSPageSize=\<number\>; IgnoreFeatureDescription=\<TRUE/FALSE\>; IgnoreSchema=\<TRUE/FALSE\>; SRSDimension=\<number\>; ProxyUsername=\<user name\>; ProxyPassword=\<password\>". See \"Additional Notes\" below.
  WFS-T                              Optional connection parameters               Syntax: "SWAPPROJCOORDS=\<TRUE/FALSE\>; SWAPGEOCOORDS=\<TRUE/FALSE\>; USERNAME=\<user name\>; PASSWORD=\<password\>; WFSFeatureClassCRStoCSF=\<repeating comma-delimited sequence in form 'featurename,crs,csffile'...\>; MaxFeatures=\<number\>; NumberOfThreads=\<number\>; HTTPRequestTimeout=\<number\>; WFSPageSize=\<number\>; IgnoreFeatureDescription=\<TRUE/FALSE\>; IgnoreSchema=\<TRUE/FALSE\>; SRSDimension=\<number\>; ProxyUsername=\<user name\>; ProxyPassword=\<password\>". See \"Additional Notes\" below.
  WMS                                Valid source string (only URI is required)   Syntax: \"\[NOCSFFOUND=\<SKIP/FAIL\>;\]URI=\<uri of the wms\>\[;USERNAME=\<username\>\]\[;PASSWORD=\<password\>\]\[;FORMAT=image/png\]\[;INI=\<fullpath and filename\>\]\". See \"Additional Notes\" below.
  WMTS                               Valid source string (only URI is required)   Syntax: \"\[NOCSFFOUND=\<SKIP/FAIL\>;\]URI=\<uri of the wmts\>\[;USERNAME=\<username\>\]\[;PASSWORD=\<password\>\]\[;FORMAT=image/png\]\[;INI=\<fullpath and filename\>\]\". See \"Additional Notes\" below.
  ---------------------------------- -------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

\* Not available in GeoMedia Objects.

\

**Note**: For information on the format of the INI files for the data
servers that use them, see the *Creating Data Server INI Files* section
of the product\'s help topics.

\
**Additional Notes on ConnectInfo for SmartStore connections:**

The **ConnectInfo** property for the SmartStore dataserver requires that
the keywords are specified using all capital letters. In addition, you
must provide the full path and file name for the DDCLOCATION and CSF
files.

The DDC and CDT files must be built by the same publishing session,
since they are related (for example, the header file contains
information that points to the data file). However, the optional CSF
file may be created separately. The CSF file can also have a different
basename, but, if so, you must specify the CSF file through the
ConnectInfo property. If you do not specify a file name for the CSF
file, the server will look for a CSF file with the same basename in the
folder where the DDC file is located.

The SmartStore data server accepts multiple DDC files, along with CDT
and CSF files, in a single connection. If you have multiple DDC files,
all of the DDC and CDT files must be provided in a single directory, and
you need to specify the directory path as the ConnectInfo parameter. You
can also specify a single CSF file to apply to all of the DDC files in a
folder. To have a separate CSF file for every DDC file, you must provide
the CSF file in the same folder, with the same basename, as the DDC
file.

If you have a single DDC, CDT, and CSF file, you must specify the full
path of the DDC file as the ConnectInfo parameter, and the three files
should all be stored in the same folder. If necessary, you can specify a
different CSF file through the ConnectInfo property.

**Additional Notes on ConnectInfo for SQL Server connections:**

For either type of Syntax (SQL Server authentication or Windows
authentication), the following keywords are interchangeable:

- Server or Data Source
- Database or Initial Catalog
- Password or PWD
- User ID or UID

**Additional Notes on ConnectInfo for Text File connections:**

For all the formats, along with the input data file, a valid format
definition file (.tfd) specified at the connection time must exist in
the specified location. A .csf file is optional but recommended. The
input file, the .tfd file and the .csf file are identified through the
connection string.

The capitalized words are keywords. Each filename is the full path to a
file of the appropriate type. Each name/value pair must be
semicolon-separated. Order is not important. The CSF keyword is
optional.

Note that you need to specify the full path to the files in the
Connection.ConnectInfo property.

Example:

Dim objConn As New Connection\
  With objConn\
    .Type = \"TextFile.GDatabase\"\
    .Name = \"Text File Connection\"\
    .Location = \"SomeName\"\
    .ConnectInfo =
\"DATA=D:\\VBAutomation\\TextFileDataserver\\cities.txt;FORMAT=D:\\VBAutomation\\TextFileDataserver\\cities.tfd;CSF=D:\\VBAutomation\\TextFileDataserver\\geographic.csf\"\
    .Mode = gmcModeReadOnly\
    .Connect\
  End With\
\
**Additional Notes on ConnectInfo for GML connections:**\
\

**Option name**

**Alternate names**

**Allowed values**

**Default value**

**Description**

NO_FC_CSFFOUND

NOCSFFOUND, NCF

ACCEPT, SKIP, FAIL

FAIL

ACCEPT -- If the software cannot automatically translate the given EPSG
code into a supported coordinate system definition, the feature class
will be served without a coordinate system.

SKIP -- If the software cannot automatically translate the given EPSG
code into a supported coordinate system definition, the feature class is
skipped and not served.

FAIL -- If the software cannot automatically translate the given EPSG
code into a supported coordinate system definition, an error is
displayed that indicates the EPSG code. Also, the connection fails.

SWAPPROJCOORDS

SwapProjectedCoordinates, SP

TRUE, FALSE

FALSE

TRUE -- Swap the projected coordinates.

FALSE -- Do not swap the projected coordinates.

SWAPGEOCOORDS

SwapGeographicCoordinates, SG

TRUE, FALSE

FALSE

TRUE -- Swap the geographic coordinates.

FALSE -- Do not swap the geographic coordinates.

EPSGCode

EPSG

Integer, valid EPSG code recognized by GeoMedia

null

These mutually-exclusive options allow override of the coordinate system
definition from the GML file, using a valid EPSG code or an existing CSF
file. The override is applied to all feature classes from the GML file.

CoordinateSystemFile

CSF

String, existing CSF file location

null

These mutually-exclusive options allow override of the coordinate system
definition from the GML file, using a valid EPSG code or an existing CSF
file. The override is applied to all feature classes from the GML file.

IgnoreSchema

IS

TRUE, FALSE

FALSE

These mutually exclusive options allow override of the schema processing
behavior of the GML parser. The default behavior is to use the schemas
defined in the GML file to generate the metadata for feature classes.

If IgnoreSchema = TRUE, the parser ignores the schemas defined in the
GML file, and the metadata for feature classes is generated by parsing
the GML file without the schemas.

schemaFile

SF

String, existing XSD file location

null

These mutually exclusive options allow override of the schema processing
behavior of the GML parser. The default behavior is to use the schemas
defined in the GML file to generate the metadata for feature classes.

If SchemaFile is set to a valid XSD file, the metadata for feature
classes is generated by using the given schema rather than the schema
present in the GML header.

InMemoryMaxFileSize

IMMFS

Integer \>= 0

500

Use this option to set the maximum size in megabytes (MB) for the GML
file to be processed in memory. Larger files are processed using a
database file.

NumberOfThreads

NOT

Integer \>= 0

3

Defines the number of threads for geometry processing. When 0,
multithreading is disabled and all processing is done on the main
thread.

The following sample connects to a GML file using the GML dataserver in
a VB client:\
\
Dim objConn As New Connection\
With objConn\
.Type = \"GML.GDatabase\"\
.Mode = gmcModeReadOnly\
.ConnectInfo =
\"NO_FC_CSFFOUND=ACCEPT;NO_GEOM_CSFFOUND=FAIL;SWAPGEOCOORDS=FALSE;SWAPPROJCOORDS=TRUE;
\"\
.ConnectionName = \"GML Connection 1\"\
.Location = "C:\\temp\\GMLdata.gml"\
.Connect\
End With\
\

**Additional Notes on ConnectInfo for I/CAD MAP connections:**

Example:

Dim objConn As Object\
Set objConn = CreateObject(\"GeoMedia.Connection\")\
\
With objConn\
.Type = \"ICADMAP.GDatabase\"\
.Name = \"I/CAD Map Connection 1\"\
.Location = "I/CAD MAP file location"\
.Mode = gmcModeReadOnly\
.ConnectInfo = \"DATA=\\\\node1\\ICADMAP\\data\\Florida\\Florida.map;\"
& \_\
         \"CSF=\\\\node1\\ICADMAP\\data\\Florida\\Florida.csf;\" & \_\
         \"INI=\\\\node1\\ICADMAP\\data\\Florida\\Florida.ini\"\
.Connect\
End With\
\

**Additional Notes on ConnectInfo for WFS and WFS-T connections:**

**Option name**

**Alternate names**

**Allowed values**

**Default value**

**Description**

SWAPPROJCOORDS

SwapProjectionCoordinates, SP

TRUE, FALSE

FALSE

TRUE -- Swap the projected coordinates.

FALSE -- Do not swap the projected coordinates.

SWAPGEOCOORDS

SwapGeographicCoordinates, SG

TRUE, FALSE

FALSE

TRUE -- Swap the geographic coordinates.

FALSE -- Do not swap the geographic coordinates.

USERNAME

USR

String

null

User name for access to a secure service.

PASSWORD

PWD

String

null

Password for access to a secure service.

WFSFeatureClassCRStoCSF

FCRS

A repeating comma-delimited sequence in the form
\'featurename,crs,csffile\'\...

null

Use this option to select the feature classes and the available
coordinate systems delivered by the service and override the coordinate
system if necessary.

When null, all classes advertised by the WFS service are served, with
their default coordinate systems.

When provided, each set of three parameters includes the following:

- If featurename (mandatory) is set, this feature class is served. The
  list of valid feature names comes from the WFS GetCapabilities
  document.

- If crs (optional) is set, this code is used instead of the default
  coordinate system. It must be set to a valid code applicable for that
  featurename (taken from GetCapabilities).

- If csffile (optional) is set, it is used for the coordinate system
  instead of trying to decode the crs code (which must be provided in
  the set). Because use of consecutive commas indicates a missing
  parameter, a CSF filename cannot include a comma.

MaxFeatures

MF

Integer \> 0

null

Specifies the maximum number of features to request from the server.
This is usually used for obtaining sample data from the server. The
default is to return all features.

NumberOfThreads

NOT

Integer \>= 0

3

Defines the number of threads for geometry processing. When 0,
multithreading is disabled and all processing is done on the main
thread.

HTTPRequestTimeout

HRT

Integer \> 0

180

Timeout in seconds for HTTP requests.

WFSPageSize

PAGESIZE, PSIZE

Integer \>= 0

100

Number of features to return for each consecutive GetFeature request, if
the WFS service provides paging functionality. If set to zero, paging is
not used in the request.

IgnoreFeatureDescription

IFD

TRUE, FALSE

FALSE

TRUE -- skip DescribeFeatureType calls and construct the data model
using GetFeature requests.

FALSE -- use DescribeFeatureType calls for constructing data model.

IgnoreSchema

IS

TRUE, FALSE

FALSE

TRUE -- ignore the schemaLocation attribute from the GetFeature GML
file.

FALSE -- use the schemaLocation attribute from the GetFeature GML file.

This option is used only when IgnoreFeatureDescription = TRUE

SRSDimension

Dimension, D

2, 3

2

Used only in case of a missing srsDimension attribute from the
GetFeature responses (GML 3.2.1 encoding) as GeoMedia does not support
compound coordinate systems and cannot determine if the data is 2D or
3D. This option does not overwrite the srsDimension value when it is
present in the GetFeature response.

ProxyUsername

PUSR, PU

String

null

Used to set a user name when the system proxy for internet access needs
authentication.

ProxyPassword

PPWD, PP

String

null

Used to set the password when the system proxy for internet access needs
authentication.

\
Because the characters ";" "," "=" are used as fixed separators in the
ConnectInfo string, there are some rules for using them when defining
values for string-type options (user names, passwords, file names). In
this case, the characters must be doubled, for example when defining a
password such as "pass=,113" the parameter must be entered as
"ProxyPassword=pass==,,113".\
\
\

**Additional Notes on ConnectInfo for WMS / WMTS connections:**

\"NOCSFFOUND\" keyword specifies the action to be taken when a matching
coordinate system file is not found for a feature class in the \"EPSG\"
folder. The applicable value for this key are:\
    SKIP - for \"Skip feature class\" option (or)\
    FAIL - for \"Abort connection and Report error\" option.\
\
For example, if the WMS / WMTS URL is
\"http://ogc.intergraph.com/alpha/request.asp\", the option for the
missing csf file is set to \"Abort connection and Report error\", the
source string value will be:
\"NOCSFFOUND=FAIL;URI=http://ogc.intergraph.com/alpha/request.asp;\"\
\
The following sample connects to a WMS using the WMS data server in a VB
client:\
\
Dim objConn As New Connection\
With objConn\
    .Type = \"WMS.GDatabase\"\
    .Mode = gmcModeReadOnly\
    .ConnectInfo =
\"NOCSFFOUND=FAIL;URI=http://ogc.intergraph.com/alpha/request.asp;\"\
    .ConnectionName = \"WMS Connection 1\"\
    .Location = \"any value is fine\"\
    .Connect\
End With\
\
\
The following sample connects to a WMTS using the WMTS data server in a
VB client:\
\
Dim objConn As New Connection\
With objConn\
    .Type = \"WMTS.GDatabase\"\
    .Mode = gmcModeReadOnly\
    .ConnectInfo =
\"NOCSFFOUND=FAIL;URI=http://ogc.intergraph.com/alpha/request.asp;\"\
    .ConnectionName = \"WMTS Connection 1\"\
    .Location = \"any value is fine\"\
    .Connect\
End With\
\

Matching csf file: If, for example, the value of the *srsName* tag
(associated with the feature) in the *GetCapabilities* response of the
WMS / WMTS is EPSG:27700, the WMS /WMTS data server looks for the
coordinate system file mapping if specified in the warehouse
configuration file, or tries to automatically find the coordinate system
for the EPSG code using the GeoreferenceService (GRS), or searches for
the coordinate system file that has the name EPSG27700.csf in the *EPSG*
folder.

For a secured service, you can provide a username and password.

The \"FORMAT\" keyword specifies the output image format (PNG/JPEG) in
which the GetMap request for WMS, GetTile request for WMTS are issued.
Two formats are available:

- image/png - if you want the output image format to be PNG. This is the
  default format.
- image/jpeg - if you want the output image format to be JPEG.

You can optionally provide a warehouse configuration file (INI file)
that contains the SRS to be used for a feature class and also a mapping
of SRS to CSF filename, in the case of WMS. In the case of WMTS, you can
provide an INI file that contains the TileMatrixSet and Encoding to be
used for a feature class and also a mapping of SRS to CSF filename. In
the absence of an INI file, the WMS / WMTS data server uses GRS / EPSG
folder lookup for the coordinate system for a SRS code and it uses -

- the first supported coordinate system as specified in the SRS tag of
  the GetCapabilities response for WMS.
- the first found TileMatrixSet that contains a supported coordinate
  system as specified by the SupportedCRS tag of the GetCapabilities
  response for WMTS.

**Additional Notes on ConnectInfo for WCS connections:**

\"NOCSFFOUND\" keyword specifies the action to be taken when a matching
coordinate system file is not found for a feature class in the \"EPSG\"
folder. The applicable value for this key are:\
    ACCEPT - for \"Ignore coordinate system\" option (or)\
    SKIP - for \"Skip feature class\" option (or)\
    FAIL - for \"Abort connection and Report error\" option.\
\
For example, if the WCS URL is
\"http://ogc.intergraph.com/alpha/request.asp\", the option for the
missing csf file is set to \"Abort connection and Report error\", the
source string value will be:
\"NOCSFFOUND=FAIL;URI=http://ogc.intergraph.com/alpha/request.asp;\"\
\
The following sample connects to a WCS using the WCS data server in a VB
client:\
\
Dim objConn As New Connection\
With objConn\
    .Type = \"WCS.GDatabase\"\
    .Mode = gmcModeReadOnly\
    .ConnectInfo =
\"NOCSFFOUND=FAIL;URI=http://ogc.intergraph.com/alpha/request.asp;\"\
    .ConnectionName = \"WCS Connection 1\"\
    .Location = \"any value is fine\"\
    .Connect\
End With\
\

Matching csf file: If, for example, the value of the *srsName* tag
(associated with the feature) in the *GetCapabilities* response of the
WFS is EPSG:27700, the WFS data server looks for the coordinate system
file mapping if specified in the warehouse configuration file, or tries
to automatically find the coordinate system for the EPSG code using the
GeoreferenceService (GRS), or searches for the coordinate system file
that has the name EPSG27700.csf in the *EPSG* folder.

For a secured service, you can provide a username and password.

You can optionally provide a warehouse configuration file (INI file)
that contains the SRS to be used for a feature class and also a mapping
of SRS to CSF filename. In the absence of an INI file, the data server
uses the first supported coordinate system as specified in the SRS tag
of the GetCapabilities response and uses GRS / EPSG folder lookup for
the coordinate system for a SRS code.

### Syntax

object.**ConnectInfo**

### Elements

object

Required. The **Connection** object.

### DataType

Read-write String if connection is closed

Read-only String if connection is open

### Remarks

The **ConnectInfo** property cannot be set if the connection is open. To
change this type-specific information for a connection, close the
connection (**Connection.Disconnect** method), set the **ConnectInfo**
property, and open the connection (**Connection.Connect** method).

The database specified by the **Connection.Location** and
**Connection.ConnectInfo** properties must be of the same database type
as specified by the **Connection.Type** property; otherwise, an error
results from **Connection.Connect**.

The **Connection**.**ConnectInfo** property corresponds to the
**SourceString** argument to GDatabase.OpenDatabase.
