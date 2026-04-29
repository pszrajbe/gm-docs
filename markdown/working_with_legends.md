### Working with Legends {#t131930 .heading3}

The legend contains the following parts:

- A title bar.
- Two legend tabs, **Display Order** and **Groups**.
- Legend entries, which you use to control the display of the objects in
  the active map window.  Legend entries can have titles, subtitles, and
  headings.
- The **Legend** right-click menu, from which you can easily access many
  commands for editing the legend or legend entries.  For more
  information, see the [Legend Right-Click
  Menu](legend_right_mouse_menu.htm "Legend Right-Click Menu"){#h130976
  .jumptemplate target="_self"} topic.

You can dock the legend in the map window wherever appropriate for your
workflow by selecting **[Position
Legend](positioning_the_legend_in_the_map_window.htm "Positioning the Legend in the Map Window"){#h131275
.jumptemplate target="_self"}** from the map window right-click menu.
 This command lets you place the legend in the following three positions
within the map window:  **Floating**, **Left** side docking, (the
default), and **Right** side docking.

When docked, you can control the relative size of the legend and map
window.  In this configuration, the legend does not obscure any data in
the map window.  Its height is fixed to that of the map window.  When
undocked, the legend occupies its traditional location as floating over
the map window.

When the map legend is floating, you can resize the legend by dragging
any corner or any edge of its frame.  When the map legend is docked on
the left side of the map window, you can resize the legend first by
hovering the cursor over the right edge of the legend until the cursor
changes to the overlay vertical bar, then by left clicking the mouse,
and then by dragging the overlay vertical bar and dropping it to any
position of the map window.  Similarly, you can resize the right side
docked legend by dragging and dropping the overlay vertical bar that
originates from the left edge.  When dragging the edge of the docked
legend, you can only resize the width of the legend because the height
of the legend is always the same as that of the map window.

### Displaying or Hiding the Legend {#displaying-or-hiding-the-legend .heading3}

If the legend is not displayed in the map window, you display it in one
of the following ways:

- From the pull-down menu, select **[Toolbox \> View \>
  Legend](turning_the_legend_on_or_off.htm "Turning the Legend On or Off"){#h131251
  .jumptemplate target="_self"}**.  A check mark next to **Legend** on
  the menu indicates that the legend display is turned on.
- Select **Legend** from the map window right-click menu.

You hide the legend in one of the following ways:

- From the pull-down menu, select **View**, and deselect **Legend**.
- Deselect **Legend** from the map window right-click menu.
- Double click the X on the legend title bar if it is displayed
  (floating legend).

### Adding Map Objects as Entries to the Legend {#adding-map-objects-as-entries-to-the-legend .heading3}

You can add the following types of map objects as entries to the legend:

- Feature classes (**[Home \> Legend \> Legends \> Add to Legend \> Add
  Legend
  Entries](adding_a_legend_entry.htm "Adding a Legend Entry"){#h131061
  .jumptemplate target="_self"}**)
- Queries (**Analysis \> Attribute \> Queries \> Display** and most
  other Analysis commands)
- Thematic displays (**Home \> Legend \> Legends \> Add to Legend \> Add
  Thematic Legend Entry**)
- Raster images (**[Home \> Legend \> Legends \> Add to Legend \> Add
  Legend
  Entries](adding_a_legend_entry.htm "Adding a Legend Entry"){#h131061_2
  .jumptemplate target="_self"}** or **Warehouse \> Images**)
- WMS layers (**[Home \> Legend \> Legends \> Add to Legend \> Add WM
  Legend
  Entry](Adding_WMS_Legend_Entry.htm "Adding a WMS Legend Entry"){#h270495
  .jumptemplate target="_self"}**)

### Legend Components {#legend-components .heading3}

**Display Order Tab**

Shows the display priorities of all the legend entries.  This is the
traditional perspective in which the order of the legend entries, from
bottom to top, dictates the order in which data is displayed.

**Groups Tab**

The **Groups** tab shows logical relationships (in terms of groups or
categories) among all the legend entries.  This offers the opportunity
to group and order legend entries independently of their display order.
 Thus, you can not only impose a user-desired grouping on the legend
entries independent of display order, but you can also perform group
manipulations (for example, turn display off) in a single step.

Both the **Display Order** tab and the **Groups** tab contain a
hierarchy of legend entries in a treeview and support similar
functionalities except that a change to the position of an legend entry
on the **Display Order** tab affects the display priorities of all the
legend entries, while a change to the position of a legend entry on the
**Groups** tab does not.

Both tabs also contain two types of legend entries in the views:
 **leaf** and **group**. The leaf legend entry displays in the map
window, and the group legend entry represents a collection of
(leaf/group) legend entries.

The two tabs share the same selection of legend entries.  That is, when
you select a legend entry in one view, the corresponding legend entry is
also selected (if present) on the other tab.  Any operation on a group
item is applied to all of its component legend entries, regardless of
whether the component legend entries are selected.  Also, when you
delete a leaf legend entry on one tab, the corresponding legend entry on
the other tab is also deleted.

Legend entries on both tabs can be moved by dragging and dropping one or
more legend entries.  All dropped legend entries will be inserted
consecutively at the drop point.  You can also copy legend entries by
pressing the Ctrl key when dragging and dropping.  When using drag and
drop, the cursor shape changes to indicate the type of dropping action
(whether the items will be placed before, after, or into the destination
legend entry).

You can access the **[Legend Entry
Properties](legend_entry_properties_dialog_box.htm "Legend Entry Properties Dialog Box"){#h130974
.jumptemplate target="_self"}** dialog box directly from the legend by
double clicking the legend entry icon.  From there you can edit the
style properties for the selected legend entry.

### Keyboard Shortcuts {#keyboard-shortcuts .heading3}

While working with the legend entries, you can use the following
shortcut keys:

- CTRL-A \-- Selects all legend entries
- HOME \-- Goes to the top of the legend.
- END \-- Goes to the end of the legend.
- PAGE UP \-- Goes up one page of the legend.
- PAGE DOWN \-- Goes down one page of the legend.
- LEFT, RIGHT, UP, and DOWN arrows \-- Navigates the treeview,
  expanding/collapsing nodes.
- CTRL-C \-- Copies the selected legend entries.
- CTRL-X \-- Cuts the selected legend entries.
- CTRL-V \-- Pastes the previously cut or copied legend entries.
- SHIFT and CTRL \-- Used in conjunction with selecting legend entries
  in a Windows-standard manner.
- DELETE \-- Deletes the selected legend entries.
- ENTER \-- Legend Entry Properties
- O \-- Display On
- F \-- Display Off
- C \-- Display by Scale
- N \-- Locatable On
- B \-- Locatable Off
- H \-- Hide
- S \-- Style Properties
- E \-- Style Scaling (Paper)
- V \-- Style Scaling (View)
- M \-- Map Window Tooltip (Name)
- X \-- Map Window Tooltip (Expression)
- Y \-- Fit by Legend Entry
- W \-- Display Data Window

``` preformatted-small
```

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Map Window Legends](131929.htm){target="_self"}                      |
|                                                                       |
| [Turning the Legend On or                                             |
| Off](turning_the_legend_on_or_off.htm){target="_self"}                |
|                                                                       |
| [Editing Legend Properties](131931.htm){target="_self"}               |
|                                                                       |
| [Manipulating Legends](131934.htm){target="_self"}                    |
+-----------------------------------------------------------------------+
