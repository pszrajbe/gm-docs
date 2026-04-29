### Creating a New Catalog Connection {#t131826 .heading3}

**New Catalog Connection** lets you connect to multiple geospatial
catalogs that are compatible with the software.  This connection is then
available for use with other catalog commands.  You can open a catalog
in read-write (GeoMedia and GeoMedia Professional only), read-only, or
closed states.

You can make the following two types of connections:

- **Access database**---Catalog is a Microsoft Access database
  (default), with the default connection name Access Catalog Connection
  *\<Number starting from 1\>*, for example, Access Catalog Connection
  1.
- **ODBC database**---Catalog is located in an SQL Server or Oracle
  database, with the default connection name ODBC Catalog Connection
  *\<Number starting from 1\>*, for example, ODBC Catalog Connection 1.

For Access, you select the location of the Microsoft Access database
file (*.mdb*) to which you want to establish a connection.  For ODBC,
you select the data source name (DSN) of the catalog to which you want
to establish a connection.  You then provide additional parameters for
the SQL or Oracle database.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}Access-based warehouses, catalogs,
and libraries all use \*.mdb files.  You should maintain these in
separate directories in order to make the individual database type more
easily found.  In addition, the software has separate folder locations
for the Access versions of these files, and you should add the word
catalog, library, or warehouse to filenames in order to distinguish them
from each other.  Oracle and SQL Server can also contain libraries and
catalogs, and the associated schemas should be named to distinguish them
from standard spatial schemas.

The **New Catalog Connection** command makes the connection to the
catalog with maximum permissions available to you.  Initially the
command tries the connection in the read-write state.  If this fails, it
tries to open the connection in read-only state.The command initially
tries to open the connection in read-only state.  

If a connection fails, it is added to the list of the catalog
connections, but its state is set to closed.  If a connection to the
same database already exists, a message is displayed telling you to use
the existing connection.  In this case, the connection is not made.

1.  Select **Manage Data \> Catalogs \> GeoMe**d**ia Catalog \> New
    Catalog Connection**.

2.  On the **New Catalog Connection** dialog box, select **Access
    database** as the **Connection type**.

    OR

    Select **ODBC database** as the **Connection type**.

3.  Change the default connection **Name** if appropriate.

4.  For Access, type the complete path of the *.mdb* file, or select the
    **Database file** through
    **[Browse](browse_for_folder_dialog_box.htm "Browse for Folder Dialog Box"){#h130918
    .jumptemplate target="_self"}**.

    OR

    For ODBC, select the **Data source name** from the drop-down list.

5.  Click **OK**.

    For Access, the connection is made.

    OR

    For ODBC, type the username and password in the SQL or Oracle dialog
    boxes that are displayed, and then the connection is made.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [GeoMedia Catalog](131822.htm){target="_self"}                        |
|                                                                       |
| [Working with Catalogs](working_with_catalogs.htm){target="_self"}    |
|                                                                       |
| [Creating a New Catalog](creating_a_new_catalog.htm){target="_self"}  |
|                                                                       |
| [Managing Catalog                                                     |
| Connections](managing_catalog_connections.htm){target="_self"}        |
|                                                                       |
| [Importing Catalog                                                    |
| Records](importing_catalog_records.htm){target="_self"}               |
|                                                                       |
| [Exporting Catalog                                                    |
| Records](exporting_catalog_records.htm){target="_self"}               |
|                                                                       |
| [Associating Catalog                                                  |
| Records](associating_catalog_records.htm){target="_self"}             |
|                                                                       |
| [Managing Data with Catalog                                           |
| Explorer](managing_data_with_catalog_explorer.htm){target="_self"}    |
|                                                                       |
| [Catalog Information](Catalog.htm){target="_self"}                    |
|                                                                       |
| [ERDAS APOLLO Catalog](APOLLO_Catalog.htm){target="_self"}            |
+-----------------------------------------------------------------------+
