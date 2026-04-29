## Catalog Explorer Dialog Box {#t131860 .heading2}

Use the **Catalog Explorer** dialog box of the **[Catalog
Explorer](managing_data_with_catalog_explorer.htm "Managing Data with Catalog Explorer"){#h131861
.jumptemplate target="_self"}** command to view, manage, and search open
catalogs and the catalog records they contain.  This dialog box has
three main sections.  The treeviews section to the left contains two
treeview panels for displaying available catalog records and search
results.  The tabs section to the right contains five tabs for viewing
important catalog record content summary, for entering search criteria,
and for performing a search.  The commands section at the bottom
contains the commands for viewing catalog record details and for loading
feature data. All tabs except **Search** are *summary* tabs.  You define
the search criteria on the **Search** tab and review the results on the
summary tabs.  Click on the tab names below for more information on the
fields and options of each tab.

### Dialog Box Options {#dialog-box-options .heading3}

**Available catalog records:**

This treeview field shows the catalog connections and the catalog
records contained in each open catalog.  When you expand any catalog
node, a connection is made to the catalog if it is not already open,
that is, the catalog connection is opened on-demand by the command but
not during the GeoWorkspace load.  You must supply a password to
establish a connection to the catalog if it is required.  A selected
catalog is highlighted to indicate that it is the active catalog and
that it can be expanded to view the catalog records.  You can only
select one catalog record at a time.  When you select a catalog record,
the metadata summary of an active record is displayed in the first four
tabs to the right of the treeview.   The icon to the left of each
catalog record indicates whether or not the item is already associated
with a feature class.

**Search results**

This list is populated with the list of titles of the search results
when a search is executed on all connected catalogs.  The search
operation is based on the search criteria entered in the **Text/Date
Criteria** and **Spatial Criteria** subtabs of the **Search** tab.  You
can select one of the catalog records in the list to view the metadata
summary.  The selection of the catalog record in the available records
treeview and in the **Search results** treeview is synchronized.  Thus,
if you select one catalog record in the **Search results**, the same
item is highlighted in the **Available catalog records**, and the
metadata summary of the selected active record is displayed in the tabs
to the right on the dialog box.   Similarly, if you select a catalog
record in the **Available catalog records** treeview, the corresponding
item in the **Search results** is selected if the item exists, and the
metadata summary of the selected record is displayed in the tabs to the
right.  When multiple catalog records are to be selected for a load
operation, you select them by selecting multiple items from the list.
 When multiple items are selected in this list, however, there is no
synchronization with the **Available catalog records** treeview and the
**Search results** treeview, and no metadata summary is displayed in the
tabs.

**View Details**

Click to view the complete content of a selected catalog record.  The
catalog record content is displayed in XML format.  The published
content includes no-browse graphics and biological elements; empty
fields are rolled up, and all metadata sections are published.  The
content also includes mandatory ISO elements.  This button is enabled
when you select one catalog record from the **Available catalog
records** or from the **Search results**.

**Load Feature Data**

Click to create, open, and use warehouse connection(s) and feature
classes in the software that are associated with the selected catalog
record(s).  This button is enabled when you select one or more catalog
records from the **Available catalog records** or from the **Search
results**.  If you need to select a single record, you can do so from
the **Available catalog records** or from the **Search results**.

### Tabs {#tabs .heading3}

[Description](description_tab_catalog_explorer.htm "Description Tab (Catalog Explorer)"){#h131862
.jumptemplate target="_self"}

[Identification](identification_tab_(catalog_explorer).htm "Identification Tab (Catalog Explorer)"){#h131864
.jumptemplate target="_self"}

[Spatial](spatial_tab_(catalog_explorer).htm "Spatial Tab (Catalog Explorer)"){#h131866
.jumptemplate target="_self"}

[Attributes](attributes_tab_(catalog_explorer).htm "Attributes Tab (Catalog Explorer)"){#h131868
.jumptemplate target="_self"}

[Search](search_tab_(catalog_explorer).htm "Search Tab (Catalog Explorer)"){#h131870
.jumptemplate target="_self"}
