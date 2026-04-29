### Creating a New Catalog {#t131825 .heading3}

**New Catalog** lets you create a new Access catalog compatible with
Access 2000 using the delivered catalog template (*.mdb*) or a custom
catalog template.  This new catalog has no catalog records when created
from the delivered template.  The command copies all existing records if
created from a template that has records.  Creating a catalog is a
two-step process.  You first select and validate a catalog template, and
then you use that template to actually create the new catalog.  This
command is similar to the **Manage Data \> Warehouses \> Warehouse \>
New Warehouse** command .

By default, this command creates the catalog from the provided catalog
template *CatalogTemplate.mdb* located in the \\*Program Files
(x86)\\Intergraph\\\<GeoMedia product\>\\Templates\\Catalogs* folder.
 This catalog template is an Access database with tables defined as per
the metadata model and containing no metadata.  Only the system-specific
tables having static data, like the system parameters and field names,
are populated.  When you select a template, the command checks whether
it is a valid GeoMedia catalog template or not.

To create the new catalog after selecting the template, you specify a
name for the catalog or select an existing *.mdb* file in the default
*\<warehouse location\>\\ Catalogs* folder.  The command then creates
the catalog based on the selected template.  If the template is valid
and it has some catalog records, all the records are copied into the new
catalog.  A template can be created to easily enter metadata information
that is the same.

When the catalog is created, a connection is opened for the new catalog,
and it is added to the CatalogConnections collection.  The name of the
catalog connection is set as the catalog name itself.  If a catalog
connection exists with same name, an incrementing digit is added to the
end of the name.

1.  Select **Manage Data \> Catalogs \> GeoMedia Catalog \> New
    Catalog**

2.  On the **Catalog Template** dialog box, select the appropriate
    catalog template; then click **Open**.

3.  On the **[New (Common) Dialog
    Box](new_common_dialog_box.htm "New (Common) Dialog Box"){#h131804
    .jumptemplate target="_self"}** dialog box, type the appropriate
    **File name**; then click **Save**.

    The template is validated and, if valid, the catalog is created.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [GeoMedia Catalog](131822.htm){target="_self"}                        |
|                                                                       |
| [Working with Catalogs](working_with_catalogs.htm){target="_self"}    |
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
