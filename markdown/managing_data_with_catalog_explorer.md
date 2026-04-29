### Managing Data with Catalog Explorer {#t131858 .heading3}

**Catalog Explorer** provides a functional and practical means for you
to manage your data and metadata.  This command provides a powerful tool
for quickly locating and previewing data sets in your GIS data library.
 You can browse catalog records from multiple catalogs and locate data
sets according to metadata keywords, attributes, time period, or
geographic area.

To use this command, at least one catalog connection must exist in the
GeoWorkspace.  When you select a catalog connection, the catalog will be
opened if it is not already open, that is, the catalog connection is
opened on-demand by the command but not during the GeoWorkspace load.
 You must supply a password to establish a connection to the catalog if
it is required.

With this command, you can view a list of open catalogs and the catalog
records that they contain.  You can then select one of the catalog
records in the Windows Explorer-style treeview and view the important
metadata content, as follows:

- Title and the Contact Person(s) for the metadata and the data set
- Preview of the map if the catalog record is associated to a feature
  class
- Basic description
- Important spatial metadata content

You can define specific criteria for searching within open catalogs as
well as to clear and redefine a search.  This search criteria for the
selection of catalog records include the following:

- Contains any or none of the listed keywords
- Contains any of the listed attributes
- Corresponds to the time period of content
- Contains the warehouse type of associated data set
- Contained in the bounding region you define

After you have executed a search based on the search criteria entered,
you can view the search results as a list of catalog records.  You can
then load the feature classes associated with the selected catalog
record(s) into an active map window, or create a new data window for
tabular data.  You can also view a detailed display of a catalog record.

To Explore Catalogs

1.  Select **Manage Data \> Catalogs \> GeoMedia Explorer**.

2.  On the **[Catalog
    Explorer](catalog_explorer_dialog_box.htm "Catalog Explorer Dialog Box"){#h131859
    .jumptemplate target="_self"}** dialog box, select the appropriate
    catalog connection to display the treeview of **Available catalog
    records**.

3.  Select the appropriate catalog record.
    1.  Select the
        **[Description](description_tab_catalog_explorer.htm "Description Tab (Catalog Explorer)"){#h131862
        .jumptemplate target="_self"}** tab to view the corresponding
        information.
    2.  Select the
        **[Identification](identification_tab_(catalog_explorer).htm "Identification Tab (Catalog Explorer)"){#h131864
        .jumptemplate target="_self"}** tab to view the corresponding
        information.
    3.  Select the
        **[Spatial](spatial_tab_(catalog_explorer).htm "Spatial Tab (Catalog Explorer)"){#h131866
        .jumptemplate target="_self"}** tab to view the corresponding
        information.
    4.  To display the map if the map display area contains the message
        **Click Show Map button to view the Map**, click **Show Map** on
        the toolbar.
    5.  Select the
        **[Attributes](attributes_tab_(catalog_explorer).htm "Attributes Tab (Catalog Explorer)"){#h131868
        .jumptemplate target="_self"}** tab to view the corresponding
        information.

4.  Select the
    **[Search](search_tab_(catalog_explorer).htm "Search Tab (Catalog Explorer)"){#h131870
    .jumptemplate target="_self"}** tab to perform a metadata search.
     Two search options are available:

    1.  Select the **Text/Data Criteria** bottom subtab; then enter the
        appropriate search criteria. You may enter keywords, attributes,
        an associated data set type to search, and a time period in
        which to search.
    2.  Select the **Spatial Criteria** bottom subtab; then enter the
        appropriate search criteria, which includes the feature class to
        display in the map and the bounding coordinates of the area on
        the map that you want to search.
    3.  Once you have entered your search criteria, click **Search**.

    The results are displayed in the **Search results** list view in the
    bottom left of the **Catalog Explorer** dialog box.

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
| [Associating Catalog                                                  |
| Records](associating_catalog_records.htm){target="_self"}             |
|                                                                       |
| [Catalog Information](Catalog.htm){target="_self"}                    |
|                                                                       |
| [ERDAS APOLLO Catalog](APOLLO_Catalog.htm){target="_self"}            |
+-----------------------------------------------------------------------+
