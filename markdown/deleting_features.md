###### Deleting Features in GeoMedia Professional and GeoMedia Advantage {#t131607 .heading6}

**Delete Feature** (GeoMedia Professional and GeoMedia Advantage) allows
you to delete features from all windows. However, the legend entry is
not affected, and you must delete it separately.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This procedure deletes all selected features, including those not
displayed in the active view.

The mode in which the command is running depends on the contents of the
select set.  If the select set is empty when you start the command,
**Delete** runs in action-object mode, which lets you delete multiple
features (one after another) during a single instance of the command.
 In this mode, you cannot clear the contents of the selected cells from
data window or use fence select or CTRL-Click select.  If the select set
contains one or more features, or when the data window is active and
there are cells selected, the command runs in object-action mode, which
lets you delete only the selected features or clear the selected cells
during the command instance.

This command will not delete the entire feature class, but only the
selected feature(s). To delete the entire feature class, use **Manage
Data \> Feature Data \> Features** . See [Working with Feature
Classes](working_with_feature_classes_gmp.htm "Working with Feature Classes"){#h131193
.jumptemplate target="_self"} for more information.

You can also use this command to delete cells in data windows. See
[Deleting Cells in Data
Windows](deleting_cells_in_data_windows.htm "Deleting Cells in Data Windows"){#h131608
.jumptemplate target="_self"} for more information.

To Delete Features in Map Windows

1.  In the active map window, click the feature to be deleted.

    The feature is shown as highlighted in the Select color.

    OR

    Go to Step 2 and select the **Delete** command first.

2.  Select **Home \> Edit \> De**l**ete \> Delete Feature** or **Vector
    \> Feature \> Delete**.

3.  If a feature has already been selected and highlighted in the map
    window, click **Yes** to confirm the deletion of the feature.

    OR

    If a feature has not already been selected, select a feature to
    delete; then click **Yes** to confirm the deletion of the feature.

``` preformatted-small
```

To Delete Features in Data Windows

1.  In the active data window, select the row corresponding to the
    feature to be deleted.

    The selected row is highlighted.

    OR

    Go to Step 2 and select the **Delete** command first.

2.  Select **Table \> Edit \> Delete**.

3.  If a feature row has already been selected, click **Yes** to confirm
    the deletion of the feature.

    OR

    If a feature row has not been selected, select the row; then click
    **Yes** to confirm the deletion of the feature.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- When you delete a cell in a data window, the cell's value is not
  copied to the Clipboard and cannot be reinserted.
- A confirmation dialog box appears before features are deleted if the
  **Confirm deletions** check box is selected in ![Application
  button](o441016.png){#f441016 .hgdalloutputslinkedgeomediatemplate
  height="24" width="45" vspace="0" hspace="0" align="bottom"
  border="0"} **\> Options \> General**.
- You cannot reinsert or paste rows or columns deleted with this
  command.
- In a map window, if the feature class for a deleted feature instance
  is on the legend, it remains on the legend even if the last feature
  instance is deleted from the map window.
- Using this command clears an existing select set.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Deleting Features](deleting_features_gmp.htm){target="_self"}        |
|                                                                       |
| [Deleting Features in GeoMedia                                        |
| Essentials](200443.htm){target="_self"}                               |
+-----------------------------------------------------------------------+
