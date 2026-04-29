## New Library Connection Dialog Box {#t131814 .heading2}

Use the **New Library Connection** dialog to specify the library
connection type appropriate for your data and any required information
for the type of connection you choose.

### Dialog Options {#dialog-options .heading3}

**Connection type**

Select a connection type from this list, which lists all the available
connection types.  The remaining options and fields available on this
dialog vary depending on the connection type you choose.  By default,
the Access connection type is selected, and the corresponding connection
properties are available on the dialog.

**Connection name**

Contains a default name of the new connection based on the type of
connection.  Keep the default name, or enter a new name.  This is a
required field.  The name value cannot contain a comma (,).

**Connection description**

Enter a description for the new library connection.  Optional.

**\<Connection Information\>**

The names of the connection information text vary depending on the
connection type.  Enter or browse for the information as appropriate for
your connection type.  Refer to the following sections for specific
information for the connections.

### Additional Connection Information for Access and Access Read-Only Connections: {#additional-connection-information-for-access-and-access-read-only-connections .heading3}

**Access Database file**

Enter or browse for the Access database file path and name.

### Additional Connection Information for Oracle Object Model Read-Only and Oracle Object model Read-Write Connections (GeoMedia Desktop tiers only): {#additional-connection-information-for-oracle-object-model-read-only-and-oracle-object-model-read-write-connections-geomedia-desktop-tiers-only .heading3}

**Use Oracle database authentication**

Select this option to use Oracle\'s built-in authentication to access
the database. This is the default selection.

**Use Windows authentication**

Select this option to use Windows authentication to access the database.

**User name**

Enter a database user name, or use the default name if supplied. This
field is only available if you have selected the Use Oracle database
authentication option.

**Password**

Enter the password for the database.  Each character will be displayed
as an asterisk (\*). This field is only available if you selected the
**Use Oracle database authentication** option.

**Host**

Enter the database host. For Oracle database authentication, this field
allows you to connect to local databases.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} GeoMedia's GDOSYS metadata schema
must be present in the Oracle database instance before you can make a
library connection to an Oracle schema.  The specific tables required by
the library commands are created automatically during the connection if
they do not already exist in the schema that is being used as a library.

### Connection Information for SQL Server Read-Only, SQL Server Read-Write Connection (GeoMedia Desktop tiers only) and SQL Server Spatial Read-Write Connection (GeoMedia Desktop tiers only): {#connection-information-for-sql-server-read-only-sql-server-read-write-connection-geomedia-desktop-tiers-only-and-sql-server-spatial-read-write-connection-geomedia-desktop-tiers-only .heading3}

**Server**

Specify the server for your database. If the SQL Administrator client is
installed, you can select a server from the list. Otherwise, enter the
name of the server.

**Use Windows authentication**

Select this option to use Windows authentication to access the database.
This is the default selection.

**Use SQL Server authentication**

Select this option to specify that you want to use SQL Server
authentication to access the database.

**User name**

Enter the user name for the database. This field is only available if
you have selected the Use SQL Server authentication option.

**Password**

Enter the password for the database. This field is only available if you
have selected the Use SQL Server authentication option. Each character
will be displayed as an asterisk (\*).

**Database**

Specify the database to use for the connection.  You can select a
database from the list of databases available on the selected server, or
you can enter the database name.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Be sure that standard GeoMedia
metadata tables exist in any SQL database that you want to use as a
library.  Standard metadata can be created using Database Utilities.
 The specific tables required by the library commands are created
automatically during the connection if they do not already exist.

### Connection Information for PostGIS Read-Write Connection (GeoMedia Desktop tiers only): {#connection-information-for-postgis-read-write-connection-geomedia-desktop-tiers-only .heading3}

**Host**

Specify the host for your database. This field is required if the
Service field value is empty.

**Port**

Specify the port number to connect to the server host. This field is
required if the Service field value is empty.

**Database**

Specify the database to use for the connection. This field is required
if the Service field value is empty.

**User name**

Enter the PostgreSQL user name to connect as. This field is required if
the Service field value is empty.

**Password**

Enter the PostgreSQL password for the database. Each character will be
displayed as an asterisk (\*). This field is required if the Service
field value is empty.

**Service**

Specify the service to use for the connection. This field is not
required.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Be sure that standard GeoMedia
metadata tables exist in any PostGIS database that you want to use as a
library.  Standard metadata can be created using Database Utilities.
 The specific tables required by the library commands are created
automatically during the connection if they do not already exist.

###  {#section .heading3}
