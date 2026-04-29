###### Deleting Feature Geometry in GeoMedia Professional and GeoMedia Advantage {#t131605 .heading6}

**Delete Feature** (GeoMedia Professional and GeoMedia Advantage) allows
you to delete features from all windows. However, the legend entry is
not affected, and you must delete it separately.

To delete feature geometry from a map window, select the features from
the map window, and select **Delete Geometry**. This command deletes
only the geometry
[column](javascript:toggleInline('131237') "column"){#h131237
.expandinginlinetemplate target="_self"}[ One group of attribute values
for all features displayed in the data window, such as the owners of
parcels of land.]{#d131237 .expandinginline style="display:none"}
contents associated with the selected features.

To delete feature geometry from a data window, select the rows in the
data window that correspond to the features that you want to delete
geometry and select **Delete Geometry**. Features chosen from a data
window will have all geometry columns contents deleted from the row.
However, any
[attribute](javascript:toggleInline('130934') "attribute"){#h130934
.expandinginlinetemplate target="_self"}[ A column or field in a
database table; nongraphic information stored in a table and linked to a
feature.]{#d130934 .expandinginline style="display:none"} data for those
features remain intact.

To Delete Feature Geometry using a Map Window

1.  Activate the map window that contains the feature geometry you want
    to delete.

    Select the geometry. Specify which geometry using the **PickQuick**
    dialog box, if necessary. See Selecting Map Objects with the Select
    Tool , [Using Fences to Select Map
    Objects](using_fences_to_select_map_objec.htm "Using Fences to Select Map Objects"){#h131229
    .jumptemplate target="_self"}, and [Using PickQuick to Select Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173
    .jumptemplate target="_self"} for more information.

2.  Select **Home \> Edit \> Delete \> Delete Geometry** or **Vector \>
    Geometry \> Delete Geometry \> Delete Geometry**.

3.  Confirm the deletion of the geometries, if necessary.

``` preformatted-small
```

To Delete Feature Geometry using a Data Window

1.  Activate a data window that contains features for which you want to
    delete geometry.

    Select the feature rows for which you want to delete geometry. See
    [Selecting Data in a Data
    Window](selecting_data_in_a_data_window.htm "Selecting Data in a Data Window"){#h131235
    .jumptemplate target="_self"} for more information.

2.  Activate the map window and select **Home \> Edit \> Delete \>
    Delete Geometry** or **Vector \> Geometry \> Delete Geometry \>
    Delete Geometry**.

3.  Confirm the deletion of the geometries, if necessary.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is available only when a map window is active.
- You must have an open,
  [read-write](javascript:toggleInline('130932') "read-write"){#h130932
  .expandinginlinetemplate target="_self"}[ A warehouse connection that
  allows you to view, analyze, and change the data.]{#d130932
  .expandinginline style="display:none"} warehouse
  [connection](javascript:toggleInline('130801') "connection"){#h130801
  .expandinginlinetemplate target="_self"}[ The link between a
  GeoWorkspace and a warehouse.]{#d130801 .expandinginline
  style="display:none"} to use this command.
- A confirmation dialog box appears before feature geometry is deleted
  if the **Confirm deletions** check box is selected in **Tools \>
  Options \> General**.
- This command deletes the geometry of a feature, but not the actual
  feature data. The feature attributes remain in the
  [warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
  .expandinginlinetemplate target="_self"}[ Source of geographic data
  for the software.]{#d130799 .expandinginline style="display:none"} in
  which it is contained. To delete both the feature geometry and feature
  attributes from the warehouse, you must use **Delete** from the
  **Edit** menu. See **Deleting Features** for more information.
- When you delete feature geometry by selecting a row from a data
  window, all geometry associated with that row is deleted. For example,
  if you have a
  [point](javascript:toggleInline('131091') "point geometry"){#h131091
  .expandinginlinetemplate target="_self"}[ A single dot on a map that
  represents the location of a feature.]{#d131091 .expandinginline
  style="display:none"} feature type and a
  [label](javascript:toggleInline('130865') "labels"){#h130865
  .expandinginlinetemplate target="_self"}[ Text strings for display in
  a map window that you insert as features in a feature class of a
  warehouse, or output as a query in a GeoWorkspace.]{#d130865
  .expandinginline style="display:none"} in that row, both geometry
  columns contents are deleted.
- After deleting the geometry of a feature, you can place new geometry
  for the feature using **Continue Geometry**. However, you cannot place
  new geometry for a label feature. See **Adding and Continuing Feature
  Geometry** for more information.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Deleting Feature                                                     |
| Geometry](deleting_feature_geometry_gmp.htm){target="_self"}          |
|                                                                       |
| [Deleting Feature Geometry in GeoMedia                                |
| Essentials](444456.htm){target="_self"}                               |
+-----------------------------------------------------------------------+
