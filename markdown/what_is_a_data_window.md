#### What is a Data Window? {#t131323 .heading4}

[Data windows](javascript:toggleInline('130868') "data window"){#h130868
.expandinginlinetemplate target="_self"}[ A formatted view of the
nongraphic attributes of features, divided vertically by columns and
horizontally by rows.]{#d130868 .expandinginline style="display:none"}
display the nongraphic
[attributes](javascript:toggleInline('130934') "attribute"){#h130934
.expandinginlinetemplate target="_self"}[ A column or field in a
database table; nongraphic information stored in a table and linked to a
feature.]{#d130934 .expandinginline style="display:none"} of a specific
[feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
or [query](javascript:toggleInline('130884') "query"){#h130884
.expandinginlinetemplate target="_self"}[ To request information from a
database; also the request itself. You run queries on feature classes
and on other queries. You can define both attribute filter and spatial
queries. Labels and joins can also be stored as queries.]{#d130884
.expandinginline style="display:none"} . Data windows do not display
[geometry](javascript:toggleInline('130938') "geometry"){#h130938
.expandinginlinetemplate target="_self"}[ The graphic representation of
a feature in the map window. Features are represented by five geometry
types: area, linear, point, compound, and graphics (labels).]{#d130938
.expandinginline style="display:none"}
[columns](javascript:toggleInline('131237') "column"){#h131237
.expandinginlinetemplate target="_self"}[ One group of attribute values
for all features displayed in the data window, such as the owners of
parcels of land.]{#d131237 .expandinginline style="display:none"} and
[spatial](javascript:toggleInline('131324') "spatial analysis"){#h131324
.expandinginlinetemplate target="_self"}[ The ability to combine the
basic data elements in the form of a question so that you can determine
the spatial relationships that exist between features. You can perform
spatial analysis by using buffer zones, queries, and thematic displays.
For example, you can run a query to locate all stores that have an area
greater than 5,000 sq. feet. Then you can create one-, three-, and
five-mile buffer zones around those stores.]{#d131324 .expandinginline
style="display:none"} index columns.

For the GeoMedia Desktop tiers, in a read-write warehouse, you can
review and edit the features and values in a data window, and any
changes you make will be reflected in the map window.  So, if you delete
a row in a data window, the corresponding feature is also deleted from
the map.

**Window \> Add /Show Windows \> New Data Window** creates a new data
window in the
[GeoWorkspace](javascript:toggleInline('130795') "GeoWorkspace"){#h130795
.expandinginlinetemplate target="_self"}[   A file through which you
view geographic data. If you are connected to a read-write warehouse,
you can also place and manipulate data from the GeoWorkspace.]{#d130795
.expandinginline style="display:none"} . A list of feature class and/or
queries appear, from which you can select the one you want to display in
the data window. You can open any number of data windows in a
GeoWorkspace to view different feature classes or queries.

The data window displays descriptions for attributes with PickLists
defined.  For editing such an attribute, a drop-down list box is
displayed in the cell.  This list contains all the available
descriptions for the attribute values as well as a blank entry
(available only if the attribute is not required).  You can insert a
value of NULL for this attribute by selecting the blank value.  You can
edit an attribute only by selecting a description from the list.

You can use the optional "SortPicklistValues" registry entry under
HKLM\\SOFTWARE\\WOW6432Node\\Intergraph\\Applications to control if you
want to sort the picklist values in ascending order. If the registry
entry is not found or is set to 1, the picklist values are sorted and
shown on the data window's drop-down list box. If the registry entry is
found and is set to 0, the picklist values are not sorted and are shown
as they are in the database.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Data Windows](131322.htm){target="_self"}                            |
|                                                                       |
| [Creating a Data Window](creating_a_data_window.htm){target="_self"}  |
|                                                                       |
| [Selecting Data in a Data                                             |
| Window](selecting_data_in_a_data_window.htm){target="_self"}          |
|                                                                       |
| [Selecting All Rows in a Data                                         |
| Window](selecting_all_rows_in_a_data_win.htm){target="_self"}         |
|                                                                       |
| [Showing Columns in a Data                                            |
| Window](showing_columns_in_a_data_window.htm){target="_self"}         |
|                                                                       |
| [Hiding Columns in a Data                                             |
| Window](hiding_columns_in_a_data_window.htm){target="_self"}          |
|                                                                       |
| [Promoting Rows in a Data                                             |
| Window](promoting_rows_in_a_data_window.htm){target="_self"}          |
|                                                                       |
| [Sorting Rows in a Data Window in Ascending                           |
| Order](sorting_rows_in_a_data_w00000256.htm){target="_self"}          |
|                                                                       |
| [Sorting Rows in a Data Window in Descending                          |
| Order](sorting_rows_in_a_data_w00000257.htm){target="_self"}          |
|                                                                       |
| [Sorting Rows in a Data Window in Multi-column                        |
| Mode](sorting_rows_datawindow_multicolumn_mode.htm){target="_self"}   |
|                                                                       |
| [Displaying the Statistics of a Column in a Data                      |
| Window](displaying_the_statistics_of_a_c.htm){target="_self"}         |
|                                                                       |
| [Changing the Contents of a Data                                      |
| Window](changing_the_contents_of_a_data_.htm){target="_self"}         |
|                                                                       |
| [Cutting Data Window                                                  |
| Data](cutting_data_window_data.htm){target="_self"}                   |
|                                                                       |
| [Copying a Data Cell or Blocks of Data                                |
| Cells](copying_a_data_cell_or_blocks_of.htm){target="_self"}          |
|                                                                       |
| [Pasting Data Window                                                  |
| Data](pasting_data_window_data.htm){target="_self"}                   |
|                                                                       |
| [Undoing Placement and Editing Modifications in GeoMedia Professional |
| and GeoMedia                                                          |
| Advantage](undoing_placement_and_editing_mo.htm){target="_self"}      |
|                                                                       |
| [Modifying Data Window                                                |
| Properties](modifying_data_window_properties.htm){target="_self"}     |
|                                                                       |
| [Using Hypertext](131372.htm){target="_self"}                         |
+-----------------------------------------------------------------------+
