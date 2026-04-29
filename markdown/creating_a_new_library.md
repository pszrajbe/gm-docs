### Creating a New Library {#t131803 .heading3}

The **New Library** command lets you create a new read-write library in
an Access database file (.mdb) only.  This command provides a simple way
of creating a library schema layout in a new database while needing
minimal input from the user.  You do not need a warehouse connection to
create a library; however, you do need such a connection to carry out
all library related workflows.

Creating a library is a two-step process.  You first select and validate
a library template, and then you use that template to actually create
the new library.  By default, this command creates the library from the
provided library template LibraryTemplate.mdb located in the \\Program
Files (x86)\\HexagonGeoMedia\\Templates\\Libraries folder.  You can,
however, choose a different template from those available in the product
template folder.  This template file acts as a seed for creating the
library.

To create the new library after selecting the template, you specify a
name for the library or select an existing .mdb file in the default
GeoWorkspaces\\Libraries folder or in any other location of your choice.
 The command then creates the library based on the selected template.
 If there is no coordinate system in the template, the command
automatically configures the coordinate system of the library using the
active coordinate system of the active GeoWorkspace.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}The principle use of the library
coordinate system is to transform spatial filters into the GeoWorkspace
coordinate system. The GCoordSystem table that may be present in the
.mdb of the library is not used to store the coordinate system of the
library.

When the library is created, a library connection is created and opened
for the new library.  The name of the library connection is set as the
library name itself.  If a library connection exists with the same name,
an incrementing digit is added to the end of the name.

1.  Select **Manage Data \> Libraries \> Library \> New Library.**
2.  On the [New (Common) Dialog
    Box](new_common_dialog_box.htm "New (Common) Dialog Box"){#h281267
    .jumptemplate target="_self"} dialog box, select the appropriate
    library template.
3.  Click **Open**.
4.  Type the appropriate **File name**; then click **Save**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Libraries](131802.htm){target="_self"}                               |
|                                                                       |
| [Creating a New Library                                               |
| Connection](creating_a_new_library_connection.htm){target="_self"}    |
|                                                                       |
| [Managing Library                                                     |
| Connections](managing_library_connections.htm){target="_self"}        |
|                                                                       |
| [Organizing Libraries](organizing_libraries.htm){target="_self"}      |
+-----------------------------------------------------------------------+
