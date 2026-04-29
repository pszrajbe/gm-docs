### Associating Catalog Records {#t131849 .heading3}

**Associate Catalog Records** lets you link a catalog record to the data
set, which is the feature class or image that it describes.  This allows
you to do the following:

- Capture certain metadata elements automatically.
- Provide a visual view of your data.
- Publish browse graphics on the fly when generating an XML report.

To use this command, at least one catalog connection must exist in the
GeoWorkspace.  When you select a catalog connection, the catalog will be
opened if it is not already open, that is, the catalog connection is
opened **on-demand** by the command but not during the GeoWorkspace
load.   You must supply a password to establish a connection to the
catalog if it is required.

To associate the catalog record, the catalog must be connected in the
read-write state.  The association information of a data set is
persisted in the catalog.  You can associate a feature class or an image
file.  Supported image file formats are the same as those of the
GeoMedia image system that are georeferenced.

You can associate a data set with a catalog record as a foreground layer
or as a background layer.  The first data set associated is called the
foreground layer.  The catalog record can be associated to a second data
set called the background layer, which helps provide a frame of
reference for the associated data set.  For example, a data set that
displays rivers in a state is more useful if a background layer showing
the state is displayed with it.  Therefore, the background layer must
have the same projection as the foreground layer.  This command
associates a data set (foreground or background) to a catalog record and
captures spatial-related metadata from the associated (foreground) data
set.  Each catalog record can point to zero, one, or two feature
classes, which are then used in map displays of the spatial data
described by the catalog record.

**Associate Catalog Records** also displays the available catalog record
titles from the connected catalogs before making an association.
 Catalog record titles are displayed along with icons to indicate
whether or not the catalog record already has an association with a
feature class as a foreground layer.

In addition, this command lets you create a new catalog record.  You can
create an entirely new catalog record or create one from an existing
catalog record.  If the latter, the new catalog record is created, and
the content of the existing catalog record with any modified FGDC
sections is copied into the new one.  Once created, you can then
associate a data set to the new catalog record.

You can also disassociate a data set from a catalog record and
re-associate a data set with a catalog record.  Disassociating a data
set breaks the link between the data set and a catalog record, updating
the relevant metadata record of the catalog.  Once disassociated, the
data set can no longer be previewed.

**Associate Catalog Records** also captures spatially related metadata
after associating a data set (foreground) to a catalog record.  The
captured information is stored in related fields in the catalog record.
 This allows synchronizing the captured metadata stored in catalog to
reflect changes to the associated data set in the foreground.  Captured
metadata elements are the following:

- **Bounding coordinates**---The limits of coverage of a data set
  expressed by latitude and longitude values.  This compound metadata
  element is stored in the Identification/Spatial domain section.
- **Attribute name**---The identity of all attributes associated with
  the feature class.  This metadata element is stored in the Entity and
  Attributes section.
- **Point and vector object information**---The type and number of
  vector or non-gridded point spatial objects in the data set.  This
  compound metadata element is stored in the Spatial Data Organization
  section.

Finally, this command lets you view the associations and complete
metadata content for a selected catalog record.  Thus, you can see the
spatial data captured during a capture operation.

To Associate a Catalog Record as a Foreground or Background Layer

1.  Select **Manage Data \> Catalogs \> GeoMedia Catalog \> Associate
    Catalog Records**.

2.  On the **[Associate Catalog
    Records](associate_catalog_records_dialog_box.htm "Associate Catalog Records Dialog Box"){#h131850
    .jumptemplate target="_self"}** dialog box, select the appropriate
    catalog connection to display the treeview of **Available catalog
    records**.

3.  Select the appropriate catalog record to associate.

4.  Select the appropriate **Dataset associations \> Foreground
    layer/Background layer** option.

    For **Foreground/Background layer**, if a feature class is
    associated to the record, warehouse connection and feature
    information is displayed.  If an image is associated to the record,
    the image folder and image file name are displayed.

    For **Background/Foreground layer**, if a feature class is
    associated to the record, warehouse connection and feature
    information is displayed.  If an image is associated to the record,
    the image folder and image file name are displayed.

5.  For a feature class, click **Associate Feature Class**.

    OR

    For an image file, click **Associate Image File**.

6.  For a feature class, on the **[Associate Feature
    Class](associate_feature_class_dialog_box.htm "Associate Feature Class Dialog Box"){#h131855
    .jumptemplate target="_self"}** dialog box, select the appropriate
    connection and **Feature class** to which the catalog record needs
    to be associated; then click **OK**.

    OR

    For an image file, on the [Associate Image
    File](browse_for_folder_dialog_box.htm "Browse for Folder Dialog Box"){#h130918
    .jumptemplate target="_self"} dialog box, select the appropriate
    connection and image file to which the catalog record needs to be
    associated; then click **OK**.

###  {#section .heading3}

To Create a New Catalog Record

Select Manage Data \> Catalogs \> GeoMedia Catalog \> Associate Catalog
Records.

1.  Click **New Catalog Record**.

2.  On the **[New Catalog
    Record](new_catalog_record_dialog_box.htm "New Catalog Record Dialog Box"){#h131853
    .jumptemplate target="_self"}** dialog box, type the **Title** of
    the new record.  Go to Step 7.

    OR

    Type the **Title** of a new record.  Continue with Step 4.

3.  Check the **Create from** check box.

4.  Select the appropriate entry from the **Catalog record** drop-down
    list.

5.  Check the appropriate **Sections to include** check boxes for the
    FGDC sections whose contents are to be copied from the existing
    catalog record into the new one.

6.  Click **OK**.

    The new catalog record is created with the user-specified title in
    the selected catalog, and the newly added catalog record is
    displayed in the **Available catalog records** treeview under the
    relevant catalog.

###  {#section-1 .heading3}

To Capture Information

Select Manage Data \> Catalogs \> GeoMedia Catalog \> Associate Catalog
Records.

1.  Select the appropriate catalog connection to display the treeview of
    **Available catalog records**.

2.  Select the appropriate catalog record.

3.  Click **Capture**.

    The metadata elements of the catalog record are updated by capturing
    relevant information from the associated foreground layer.

###  {#section-2 .heading3}

To View Catalog Details

Select Manage Data \> Catalogs \> GeoMedia Catalog \> Associate Catalog
Records.

1.  Select the appropriate catalog connection to display the treeview of
    **Available catalog records**.

2.  Select the appropriate catalog record.

3.  Click **View Details**.

    A system supported browser window is opened, and the metadata
    content is displayed as an XML file using the ViewDetails.xsl style
    sheet.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [GeoMedia Catalog](131822.htm){target="_self"}                        |
|                                                                       |
| [Working with Catalogs](working_with_catalogs.htm){target="_self"}    |
|                                                                       |
| [Creating a New Catalog](creating_a_new_catalog.htm){target="_self"}  |
|                                                                       |
| [Creating a New Catalog                                               |
| Connection](creating_a_new_catalog_connection.htm){target="_self"}    |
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
| [Managing Data with Catalog                                           |
| Explorer](managing_data_with_catalog_explorer.htm){target="_self"}    |
|                                                                       |
| [Catalog Information](Catalog.htm){target="_self"}                    |
|                                                                       |
| [ERDAS APOLLO Catalog](APOLLO_Catalog.htm){target="_self"}            |
+-----------------------------------------------------------------------+
