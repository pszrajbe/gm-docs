### Exporting Catalog Records {#t131841 .heading3}

**Export Catalog Records** lets you output multiple catalog records for
distribution of data, for submission to a metadata clearinghouse, for
exchange with other users, and for general viewing outside of GeoMedia,
that is, using Web-browser software.  This command exports the catalog
records from a specified catalog into files of a selected format in a
specified destination folder.  The default destination folder is the
*\\Catalogs* subfolder of your *\\Warehouses* folder.  This command
generates one or more files for each exported metadata record.  

### The Difference between Exporting and Publishing {#the-difference-between-exporting-and-publishing .heading3}

The **Export Catalog Records** command produces two kinds of metadata
files.  While the results may seem similar, the intent of the two groups
of file types is different, as follows:

- Catalog records that are exported are intended for exchange with other
  catalog users, and for use in other software applications.
- Catalog records that are published are intended for general viewing
  outside of catalog; usually with Web-browser software.

HTML files are exclusively for viewing, and GCE files are exclusively
for export to other catalog users.  TXT files can be used for either,
and XML files may be created for file exchange or -- when a style sheet
reference is included -- for viewing.

To use the **Export Catalog Records** command, at least one catalog must
exist in the GeoWorkspace.  When you select a catalog, a connection is
made to the catalog if it is not already open, that is, the catalog
connection is opened on-demand by the command but not during the
GeoWorkspace load.  You must supply a password to establish a connection
to the catalog if it is required.

You can export catalog records into the following file formats selected
on the **Export** tab of the **[Export Catalog
Records](export_catalog_records_dialog_box.htm "Export Catalog Records Dialog Box"){#h131842
.jumptemplate target="_self"}** dialog box: HTML, TXT (FGDC), GCE, XML
(FGDC), and XML (ISO). Each format lets you select different parameters
on the **Advanced** tab.

Each export generates log files (*.log*) listing the results of the
export operation.  There are two types of log files, an individual log
file for each catalog record exported and a summary log file for the
entire export operation.  The log files are output to the export folder.

1.  Select **Manage Data \> Catalogs \> GeoMedia Catalog \> Export
    Catalog Records**.

2.  On the
    **[General](general_tab_(export_catalog_records).htm "General Tab (Export Catalog Records)"){#h131845
    .jumptemplate target="_self"}**
    [tab](general_tab_(export_catalog_records).htm "General Tab (Export Catalog Records)"){#h131845_2
    .jumptemplate target="_self"} of the **Export Catalog Records**
    dialog box, select the appropriate **Catalog** connection from the
    drop-down list.

3.  Select the appropriate open catalog record(s) from the **Records**
    list.

4.  Select the appropriate **Export format** option.

5.  Type the appropriate location where the export files are to be saved
    in the **Export folder** field, or use **Browse** to select it.

6.  Select the
    **[Advanced](export_catalog_records_dialog_box.htm "Export Catalog Records Dialog Box"){#h131847
    .jumptemplate target="_self"}**
    [tab](export_catalog_records_dialog_box.htm "Export Catalog Records Dialog Box"){#h131847_2
    .jumptemplate target="_self"}; then set the available parameters
    appropriately.

    If the style sheet you want to use is available on your network,
    browse to its location, and select the XSL file you want to use.
     Click **Open** and **OK**. Until you change this selection, the
    catalog will publish all XML (ISO) metadata records with a link to
    this style sheet.

    Some users map network drives to their machines with the possibility
    of remapping in the future. If this applies to you, you may want to
    use a UNC pathname, for example,
    *\\\\gisdataserver\\metadata\\My_Style.XSL* as opposed to placing a
    drive letter in the path. If you remap using a UNC, you will not
    have to reattach to the database.

    If you want to publish XML metadata on the Web and the style sheet
    you want to use is available on a web site, do not browse to its
    location---instead, type or paste in the full URL for the style
    sheet, such as *http://www.gisdataserver.org/metadata/My_Style.XSL*.

7.  Click **Apply**.

    The status of the export for the selected records is displayed in
    the status bar, the selected catalog records are exported, and the
    files are stored in the destination folder.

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
