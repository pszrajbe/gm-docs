## Catalog Connections Dialog Box {#t131832 .heading2}

The **Catalog Connections** dialog box appears when you select the
**Catalog Connections** command.  Use this dialog box to manage
connection information of catalogs.

### Dialog Box Options {#dialog-box-options .heading3}

**Connection grid**

All catalog connections present in the GeoWorkspace are displayed in the
connection grid.  The columns in the grid are read-only.

**Name**

For the GeoMedia Desktop tiers: Displays an alphabetical list of the
catalog connection names with an icon at the start of the grid cell
indicating that the file is Open Read-Write, Open Read-Only, or Closed.

For GeoMedia Viewer: Displays an alphabetical list of the catalog
connection names with an icon at the start of the grid cell indicating
that the file is Open Read-Only or Closed.

**Type**

Displays the catalog connection type, Access or ODBC.

**Catalog**

Displays the location of the database *.mdb* file for an Access database
or the data source name for an Oracle or SQL Server database.  You can
edit the location of the catalog using the **Properties**  button but
not directly from the cell of the grid.

**Open Connection**

With a closed connection name selected, click this button to open the
connection.  If the catalog connection is of the ODBC type and requires
a password in order to connect, you will be prompted for the password.

**Close Connection**

With an open connection name selected, click this button to close the
connection.

**New**

Select this button to open the **New Catalog Connection** dialog box
from which you can make a new catalog connection.  This new catalog
connection will be added to the Catalog connections collection so that
it is available for all the catalog commands.  A new row is added to the
**Connections grid** for the newly established connection.

**Properties**

With a connection selected, click this button to display the **Catalog
Connection** dialog box from which you can edit the catalog connection
information.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When you **Cancel** from the
**Catalog Connection** dialog box, no changes are made -- this offers
convenient browsing of the connection parameters.  When you **OK** out
of the **Catalog Connection** dialog box, it remembers the Catalog
connection status, closes the connection, makes the necessary changes,
and reopens the connection with its original status. The changed
connection information gets updated in the **Connections grid** and also
gets updated in the connections collection.

**Delete**

Click to remove the selected connection(s). You will be prompted to
confirm the deletion.
