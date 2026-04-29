##### Queued Edit Data Window {#t115209 .heading5}

The **Queued Edit Data Window** displays the non- graphic attributes of
the active items.  It does not display geometry attributes or spatial
attributes.  You can set an option for the **Queued Edit Data Window**
to open when a queue is selected.

![](o115210.png){#f115210 .hgdalloutputslinkedgeomediatemplate
height="215" width="540" vspace="0" hspace="0" align="bottom"
border="0"}

The **Queued Edit Data Window** indicates the item that is displayed in
the **Queued Edit Map Window**.  If you change the active row in the
**Queued Edit Data Window**, the **Queued Edit Map Window** view moves
to the location of that item, and the **Queued Edit** control shows the
item number that corresponds to the active row.

If you have a read-write warehouse connection, you can review and edit
the features and values in the **Queued Edit Data Window**.  Any changes
you make are reflected in the **Queued Edit Map Window** and other map
windows.   In static queues, you cannot delete rows from the **Queued
Edit Data Window**.  In dynamic queues, you may be able to delete rows,
depending on what command created the queue.

Using the Data Window

- To edit an attribute value in one of the columns, click the existing
  value and over type it.  This option is available only if the rows are
  editable (white).  If the rows are gray, they are not editable.
- To delete a row from the **Queued Edit Data Window**:

1.  Select the row by clicking the box to the left of the row.

    The row highlights.

    ![](o115211.png){#f115211 .hgdalloutputslinkedgeomediatemplate
    height="215" width="540" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  In GeoMedia, select **Home \> Edit \> Delete \> Delete Feature\>
    Delete** or **Vector \> Feature \> Delete**.

3.  On the confirmation dialog box, click **Yes**.

- If you delete a row and then want to undo the delete, click the
  GeoMedia **Undo** button, or select **Edit \> Undo** in GeoMedia.

  The deleted row is undeleted and becomes the last row on the **Queued
  Edit Data Window.**

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [User Interface](115153.htm){target="_self"}                          |
|                                                                       |
| [Queued Edit in                                                       |
| GeoMedia](queued_edit_in_geomedia.htm){target="_self"}                |
|                                                                       |
| [Queued Edit Dockable                                                 |
| Control](queued_edit_dockable_control.htm){target="_self"}            |
|                                                                       |
| [Queued Edit Map Window](queued_edit_map_window.htm){target="_self"}  |
|                                                                       |
| [Displaying the Queued Edit Data                                      |
| Window](displaying_the_queued_edit_data_window.htm){target="_self"}   |
|                                                                       |
| [Closing a Queue](closing_a_queue.htm){target="_self"}                |
+-----------------------------------------------------------------------+
