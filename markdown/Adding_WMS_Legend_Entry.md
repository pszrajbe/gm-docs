#### Adding a WMS Legend Entry {#t253695 .heading4}

Use **Add WMS Legend Entry** to display the WMS (Web Map Service)
hierarchy and to generate legend entry groups from the hierarchical WMS
layers in the GeoMedia legend. This command lets you display the WMS
layers in a hierarchical manner by selecting the appropriate WMS layers,
which you can reorder. The styles for the selected layer can be basic
WMS or Styled Layer Descriptor (SLD) WMS.

The command issues a single GetMap request for all the selected layers
and creates a hierarchical legend entry on the GeoMedia legend. On the
**Display Order** tab of the legend view control, one legend entry is
created with the title that matches the WMS legend entry title input on
the dialog box. On the **Groups** tab, the same legend entry is also
added. Under this legend entry, sub-legend entries are created that
depict the hierarchy of the selected layers. You cannot perform any
standard legend entry operation on these sub-legend entries.

You can also select a date/time value to be used as the time dimension
in the GetMap request to WMS. Once created, you can edit (change
ordering, style, time parameter, or SLD specification) a legend entry as
needed.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}At least one open WMS connection is
required in the GeoWorkspace to use this command.

To Add a WMS Legend Entry

1.  Select **Home \> Legend \> Legends \> Add to Legend \> Add WMS
    Legend Entry**.
2.  Select a WMS connection from the **Connection** pull-down list on
    the **[Add WMS Legend
    Entry](Add_WMS_Legend_Entry_DB.htm "Add WMS Legend Entry Dialog Box"){#h266006
    .jumptemplate target="_self"}** dialog box to display the layers in
    the **WMS layers** treeview.
3.  *Optional:* Check the **Styled Layer Descriptor** check box, type
    the appropriate URL in the **SLD URL** field to populate the
    **Available styles for the selected layer** pull-down list with
    styles from the SLD for the selected layer
4.  Select the appropriate items from the treeview using the check
    boxes.
5.  *Optional*: Reorder the layers as needed.
6.  *Optional*: Select one of the styles from the **Available styles for
    the selected layer** pull-down list, or leave it blank to use the
    default.
7.  *Optional:* Check the **Include time parameter** check box, and then
    select the appropriate value from the pull-down list, using the Use
    this date or Use current options as appropriate.
8.  Accept the default **Legend entry title**, or type an appropriate
    name.
9.  Click **OK** to create the hierarchical legend entry on the GeoMedia
    legend and to display the image in the map window.

``` preformatted-small
```

To Edit a WMS Legend Entry

1.  Select the legend entry to be edited on the active legend.

2.  Select the **Legend Entry Properties** command from the right click
    menu on the selected legend entry.

    The **[Legend Entry
    Properties](legend_entry_properties_dialog_box.htm "Legend Entry Properties Dialog Box"){#h290530
    .jumptemplate target="_self"}** [dialog
    box](legend_entry_properties_dialog_box.htm "Legend Entry Properties Dialog Box"){#h290530_2
    .jumptemplate target="_self"} is displayed.

    - *The layers displayed are from the capabilities of the WMS
      connection that was used to create the legend entry.*
    - *Layers that were used to create the selected legend entry are
      shown selected.*

3.  Edit the legend entry definition using the various controls on the
    dialog box.

4.  Click **OK** to reflect the changed legend entry definition.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Editing Legend Properties](131931.htm){target="_self"}               |
|                                                                       |
| [Adding a Legend Entry](adding_a_legend_entry.htm){target="_self"}    |
|                                                                       |
| [Editing the Style of a Legend                                        |
| Entry](editing_the_style_of_a_legend_en.htm){target="_self"}          |
|                                                                       |
| [Editing the Title or Subtitle of a Legend                            |
| Entry](editing_the_title_or_subtitle_of_a_legend.htm){target="_self"} |
|                                                                       |
| [Controlling the Display Scale of a Legend                            |
| Entry](controlling_the_display_scale_of.htm){target="_self"}          |
|                                                                       |
| [Deleting a Legend                                                    |
| Entry](deleting_a_legend_entry.htm){target="_self"}                   |
|                                                                       |
| [Turning the Display of Graphics Associated with a Legend Entry On or |
| Off in a Map                                                          |
| Window](turning_the_display_of_graphics_.htm){target="_self"}         |
|                                                                       |
| [Making Graphics Associated with a Legend Entry Locatable in a Map    |
| Window](making_graphics_associated_with_.htm){target="_self"}         |
+-----------------------------------------------------------------------+
