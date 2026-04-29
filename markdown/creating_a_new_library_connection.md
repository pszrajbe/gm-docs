### Creating a New Library Connection {#t131806 .heading3}

Use **New Library Connection** to connect to libraries that are
compatible with GeoMedia.  This connection is then available to be used
with other library commands.  You can open a library in read-write or in
read-only mode.

Regarding the compatibility of the library data store with the library
software, note the following:

- When connecting in read-write mode, if the version of the library is
  lower than the schema version supported by GeoMedia, a message asks if
  you want to upgrade the schema. If the schema of the library is not
  upgraded, the library opens in read-only mode.
- If the schema version of the library is higher than the version
  supported by the software, a message displays that the library cannot
  be opened.

You can make the following types of connections:

- Access
- Access Read-Only
- Oracle Object Model Read-Only
- Oracle Object Model Read-Write (GeoMedia Desktop tiers only)
- SQL Server Read-Only
- SQL Server Read-Write (GeoMedia Desktop tiers only)
- SQL Server Spatial Read-Write (GeoMedia Desktop tiers only)
- PostGIS Read-Write (GeoMedia Desktop tiers only)

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When using Oracle, only the owner
of the library can connect to the library.

Library connections are made with whatever database permissions are
available to the user making the connection.  When using the read-write
Oracle, PostGIS, SQL Servers and SQL Server Spatial, if the permissions
are not available for read-write access, the connection reverts to a
read-only state.  If a connection to the same database already exists, a
message tells you to use the existing connection, and the connection is
not made.

You can also create a new connection to the library by using the **New**
button of the **[Library
Connections](managing_library_connections.htm "Managing Library Connections"){#h131807
.jumptemplate target="_self"}** command, as follows:

1.  Select **Manage Data \> Libraries \> Library \> New Library
    Connection**.

2.  On the **[New Library
    Connection](new_library_connection_dialog_box.htm "New Library Connection Dialog Box"){#h131813
    .jumptemplate target="_self"}** dialog, select a **Connection type**
    from the list.  By default, the selected type is Access.

3.  Change the **Connection name** or keep the default. (The connection
    name should not contain a comma (,) character.)

4.  *Optional:*  Enter the **Connection description**.

5.  If the connection type selected is either **Access** or **Access
    Read-Only**, type the complete path of the *.mdb* file in the
    **Access** **Database file** text box, or select it by clicking
    **Browse**.

    OR

    If the connection type selected is **Oracle Object Model
    Read-Only/Read-Write**, choose the mode of authentication and enter
    the user name, password, and Host string. Before making a library
    connection, the GDOSYS metadata schema must be present in the
    database instance and contain the required library metadata.  During
    the connection, if the tables required by the library commands are
    not present, they are created automatically.

    OR

    If the connection type selected is **SQL Server
    Read-Only/Read-Write** or **SQL Server Spatial Read-Write**, choose
    the server and mode of authentication.  Enter the user name,
    password, and the database.  A SQL Server or SQL Server Spatial
    database requires the existence of standard GeoMedia metadata prior
    to making a library connection.  This metadata can be created using
    Database Utilities.  During the connection, if the tables required
    by the library commands are not present, they are created
    automatically.

    OR

    If the connection type selected is **PostGIS Read-Write**, specify
    the host, port, database, user name, password, service.  A PostGIS
    database requires standard GeoMedia metadata before a library
    connection is made.  This metadata can be created by using Database
    Utilities.  During the connection, if the tables required by the
    library commands are not present, they are created automatically.

6.  Click **OK** to make the library connection.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Access-based warehouses, catalogs, and libraries all use *\*.mdb*
  files.  Maintain these in separate directories in order to find the
  individual database type easily. GeoMedia has separate folder
  locations for the Access versions of these files, so add the word
  *catalog*, *library*, or *warehouse* to filenames in order to
  distinguish them from each other.  Oracle, PostGIS, SQL Server and SQL
  Server Spatial can also contain libraries and catalogs, so name the
  associated schemas to distinguish them from standard spatial schemas.
- Click **Cancel** at any point to exit the command and to dismiss the
  dialog without any processing.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Libraries](131802.htm){target="_self"}                               |
|                                                                       |
| [Creating a New Library](creating_a_new_library.htm){target="_self"}  |
|                                                                       |
| [Managing Library                                                     |
| Connections](managing_library_connections.htm){target="_self"}        |
|                                                                       |
| [Organizing Libraries](organizing_libraries.htm){target="_self"}      |
+-----------------------------------------------------------------------+
