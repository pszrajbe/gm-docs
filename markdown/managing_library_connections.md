### Managing Library Connections {#t131808 .heading3}

**Library Connections** manages the connection information of a library
connection in a manner similar to the **Manage Data \> Warehouses \>
Warehouse \> Warehouse Connections** command. **Library Connections**
lets you perform the following:

- Make a new library connection.
- Review a list of all available library connections in a GeoWorkspace.
- Change the state of library connection(s) (For GeoMedia and GeoMedia
  Professional: open read-write, open read-only, or closed. For GeoMedia
  Viewer: open read-only or closed).
- Edit the library connection parameters (properties) of an existing
  library connection for the data server involved.
- Delete the existing open or closed library connection(s).

You display the appropriate connection properties for the data server
involved, and you edit those properties by clicking the **Properties**
button.  After reviewing the connection properties, you can then edit
them as necessary for your workflow.

Concerning compatibility of the library data store with the library
software, the command informs you of the need to upgrade the schema
while connecting in read-write mode and in the case of failure to
connect due to forward incompatibility, as follows:

- When connecting in read-write mode, if the version of the library is
  lower than the schema version supported by the software, a message
  asks whether you want to upgrade the schema or not.  If the schema of
  the library is not upgraded, the library is opened in read-only mode.
- If the schema version of the library is higher than the version
  supported by the software, a message tells you that the library cannot
  be opened.

To Open or Close Library Connections

1.  Select **Manage Data \> Libraries \> Library \> Library
    Connections**.
2.  On the **[Library
    Connections](library_connections_dialog_box.htm "Library Connections Dialog Box"){#h131809
    .jumptemplate target="_self"}** dialog box, select the row selector
    of the row(s) whose open/close status you want to change.
3.  For GeoMedia and GeoMedia Professional, click the appropriate **Open
    Connection**, **Open Read- Only**, **Reopen Connection**, or **Close
    Connection** button. For GeoMedia Viewer, click the appropriate
    **Open Read-Only**, **Reopen Connection**, or **Close Connection**
    button.

``` preformatted-small
```

To Create a New Library Connection

1.  Select **Manage Data \> Libraries \> Library \> Library
    Connections**.
2.  Click **New**.
3.  On the **[New Library
    Connection](new_library_connection_dialog_box.htm "New Library Connection Dialog Box"){#h131813
    .jumptemplate target="_self"}** dialog box, enter the connection
    information appropriate to your library connection.
4.  Click **OK** to make the connection.

``` preformatted-small
```

To View or Edit Library Connection Properties

1.  Select **Manage Data \> Libraries \> Library \> Library
    Connections**.
2.  On the **Library Connections** dialog box, select the row of the
    connection whose properties you want to view or edit.
3.  Click **Properties**.
4.  Edit the server-specific properties appropriately.
5.  Click **OK**.

``` preformatted-small
```

To Delete Library Connections

1.  Select **Manage Data \> Libraries \> Library \> Library
    Connections**.
2.  On the **Library Connections** dialog box, select the row selector
    of the row(s) that you want to delete.
3.  Click the **Delete** button.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Libraries](131802.htm){target="_self"}                               |
|                                                                       |
| [Creating a New Library](creating_a_new_library.htm){target="_self"}  |
|                                                                       |
| [Creating a New Library                                               |
| Connection](creating_a_new_library_connection.htm){target="_self"}    |
|                                                                       |
| [Organizing Libraries](organizing_libraries.htm){target="_self"}      |
+-----------------------------------------------------------------------+
