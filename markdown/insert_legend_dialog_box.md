## Insert Legend Dialog Box {#t132206 .heading2}

(Layout Window Only)

Use this dialog box with the **Insert Legend** command to insert a map
legend into a layout sheet, using the legend of the selected map
frame\'s originating map window for reference.  In addition to the
options on this dialog box, right clicking on a selected item in the
treeview will open a right-click menu containing easy access to some of
these option and a few additional commands.  See the [Insert Layout
Legend Right-Click
Menus](insert_layout_legend_right_mouse_menus.htm "Insert Layout Legend Right-Click Menus"){#h132207
.jumptemplate target="_self"} topic for more information.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  The treeview and options on this
dialog box are the very same functions available on the **Legend** tab
of the [Layout Legend
Properties](layout_legend_properties_dialog_box.htm "Layout Legend Properties Dialog Box"){#h132209
.jumptemplate target="_self"} dialog box.

### Dialog Box Options {#dialog-box-options .heading3}

**Legend treeview**

Use the treeview to review and modify the layout legend.  The treeview
lists all of the feature types from the legend in the originating map
window, including images.  The treeview displays the number of columns,
in which each column entry is displayed, the order within that column,
and a thumbnail of the key.  By default, the treeview is expanded,
displaying one column with the entries in the order in which they appear
in the map window legend.  The hidden attribute is set according to the
properties of the legend properties (show legend entry, collapse legend
entry, display by scale, and the plot scale).  By default, if an entry
is hidden in the originating map window, it is not displayed on the
treeview.  If an entry is displayed in the treeview and its
corresponding feature has its display turned off in the legend of the
originating map window legend, the entry remains in the treeview.  The
treeview does not support the selection of multiple items at a time.

You can manually rearrange the order of some items in the treeview with
drag and drop.  Nodes in the treeview that are available for drag and
drop include the legend columns and legend entries.  These nodes can be
moved within a column or across columns.  (The legend title node cannot
be moved.)  The selected node can be dragged and dropped onto another
node, where it will then be moved below the destination node it was
dropped upon.

If a column node is dropped onto the legend title node, the selected
column and all its entries will be dropped below the legend title node,
becoming the first column in the treeview.  If a column node is dropped
onto another column node, the selected node and all its entries will be
dropped below the destination column.  If a column node is dropped onto
an entry node, the selected node and all its entries will be dropped
below the column where the destination entry node resides.  As column
nodes are shifted within the treeview, the columns are automatically
renumbered to reflect their new position in the treeview.

Entry nodes cannot be dropped onto the legend title node.  If an entry
node is dropped onto a column node, the selected entry will be dropped
below the column node, becoming the first entry node in that column.  If
an entry node is dropped onto another entry node, the selected entry
will be dropped below the destination node.

**Properties**

When the legend title node is selected, click to open the [Legend
Properties](legend_properties_dialog_box_layout.htm "Legend Properties Dialog Box (Layout)"){#h132211
.jumptemplate target="_self"} dialog box.  When an entry node is
selected, click to open the [Legend Entry
Properties](legend_entry_properties_dialog_box_layout.htm "Legend Entry Properties Dialog Box (Layout Window)"){#h132215
.jumptemplate target="_self"} dialog box, where the contents vary base
on the selected geometry type.

**Add**

Click to add nodes to the treeview.  If the legend title node is
selected and you click **Add**, an empty column is added below the
legend title node, becoming the first column in the treeview.  If a
column node is selected and you click **Add**, the [Add Legend
Entries](add_legend_entries_dialog_box_layout.htm "Add Legend Entries Dialog Box (Layout)"){#h132213
.jumptemplate target="_self"} dialog box appears, where you can select
from the list of available entries that will be added below the selected
column, becoming the first entry within the column, when you return to
the treeview.  If an entry node is selected and you click **Add**, the
**Add Legend Entries** dialog box appears, where you can select from the
list of available entries.  When you return to the treeview, the entry
or entries you selected will be added below the currently selected
entry.

**Distribute**

Select to evenly distribute all the legend entries displayed in the
treeview across the available columns (note that the last column may
have fewer items.)

**Up**

If a column node is selected, click **Up** to move that column (and all
its contents) up above the previous column.  The columns are
automatically renumbered to reflect their new positions within the
treeview.  If an entry node is selected, click **Up** to move the entry
up one position within the column.  If it is the first entry in a
column, it is moved below the last element in the previous column.  This
button is not enabled if the legend title node or the first entry in the
first column is selected.

**Down**

If a column node is selected, click **Down** to move that column (and
all its contents) down below the following column.  The columns are
automatically renumbered to reflect their new positions within the
treeview.  If an entry node is selected, click **Down** to move the
entry down one position within the column. If it is the last entry in a
column, it is moved above the first element in the following column.
 This button is not enabled if the legend title node, the last column,
or the last entry in the last column is selected.
