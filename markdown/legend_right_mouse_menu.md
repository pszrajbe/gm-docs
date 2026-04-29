## Legend Right-Click Menu {#t130977 .heading2}

The **Legend** right-click menu is accessed by clicking the right mouse
button while the cursor is anywhere inside the legend.  The options
available on the menu vary, as noted below, depending on where the
cursor is when the menu is opened.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Many of the right-click menu commands allow you to perform the action
  on multiple legend entries.  Multiple legend entries may be selected
  using the standard CTRL or SHIFT key action.  When selecting a legend
  entry that is a group, the action will also automatically select each
  of the components contained within the group.
- Some legend entries may be read-only, in which case you may not be
  able to perform operations such as **Display On/Off**, **Locatable
  On/Off**, **Style Properties**, and so forth.

### Menu Options {#menu-options .heading3}

**Display On**

Sets the display of the selected legend entry to **On**.  One or more
legend entries may be selected.

**Display Off**

Sets the display of the selected legend entry to **Off**.  One or more
legend entries may be selected.

**Display by Scale**

Sets the display of the selected legend entry to **By Scale** to display
the data according to a display scale range.  One or more legend entries
may be selected.

**Display Scale Range**

Opens the **[Scale
Range](scale_range_dialog_box.htm "Scale Range Dialog Box"){#h130978
.jumptemplate target="_self"}** dialog box, which allows you to set the
display scale range of the selected entry for displaying graphics in the
map window.  One or more legend entries may be selected.

**Locatable On**

Specifies that the map objects associated with the legend entry are
[locatable](javascript:toggleInline('130990') "locatability"){#h130990
.expandinginlinetemplate target="_self"}[ A characteristic that
determines whether a map object can be located with the select
tool.]{#d130990 .expandinginline style="display:none"} in the map
window.  An icon appears to the left of an entry on the legend in the
map window for a locatable entry. The icon will appear with a scale bar
underneath it if the display method of the map object is set to **By
Scale**.  See [Controlling the Display Scale of a Legend
Entry](controlling_the_display_scale_of.htm "Controlling the Display Scale of a Legend Entry"){#h130992
.jumptemplate target="_self"} for more information.  One or more legend
entries may be selected.

**Locatable Off**

Specifies the map objects associated with the legend entry are **not**
locatable in the map window.  See [Controlling the Display Scale of a
Legend
Entry](controlling_the_display_scale_of.htm "Controlling the Display Scale of a Legend Entry"){#h130992_2
.jumptemplate target="_self"} for more information.

**Add Subtitle**

Adds a default subtitle to the selected legend entry in edit mode and
allows you to edit the subtitle.  Only one legend entry without a
subtitle may be selected.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To edit the new or any existing
subtitle, you can enter the edit mode by clicking the title or subtitle
area of an already selected item.  Confirm the change by pressing the
Enter key or by clicking outside the edit box.

**Hide**

Hides the selected legend entry on the legend.  The feature is still
displayed in the map window.  One or more legend entries may be
selected.

**Show Legend Entries**

Opens the **[Show Legend
Entries](show_legend_entries_dialog_box.htm "Show Legend Entries Dialog Box"){#h130996
.jumptemplate target="_self"}** dialog box, which allows you to dictate
which legend entries to display in the legend.

**Load Data**

Loads the data for the selected legend entries.  One or more legend
entries may be selected.  This menu command is only available when the
legend is displayed in the map window.

**Style Properties**

Opens the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box, which allows you to edit the
style properties of the selected legend entry.  Only one legend entry
may be selected.

**Style Scaling**

Opens a submenu that allows you to set the style scaling mode of the
selected legend entries.  One or more legend entries may be selected.

**Paper**

Sets **Paper** as the style scaling mode on all selected legend entries.
 The **Paper** setting means that the style size will be based on the
nominal map scale for the selected legend entries.  In other words, the
styles are rendered at the nominal map scale and they increase or
decrease is size as you zoom in or zoom out away from the nominal map
scale.  The menu item is displayed with a check mark if all selected
legend entries are currently in **Paper** style scaling mode.

**View**

Sets **View** as the style scaling mode on all selected legend entries.
 The **View** setting means that the style size will be the size defined
when displayed in the map view, no matter what the map display scale of
the map view is.  The menu item is displayed with a check mark if all
selected legend entries are currently in **View** style scaling mode.

**Map Window ToolTip**

Opens a sub menu for specifying the map window ToolTip of the selected
legend entry.  The map window ToolTip is displayed when you use the
Select Tool command and hover the cursor over a feature in the window
and as a ToolTip in the PickQuick interface. When the PickQuick cursor
glyph (ellipsis) is displayed on the Select Tool, as you move the cursor
over a button on the PickQuick dialog box, a ToolTip is displayed
showing the name and feature class or query of the highlighted item

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can set the map window ToolTip
on the Thematic Legend (top level) Entry and in doing so set all the
thematic legend entries under the top-level thematic.

**None**

Removes the map window ToolTip definition of the selected legend entry
so that no ToolTip is displayed for the features when the cursor hovers
over them.  If no ToolTip definition exists, the **None** menu item will
be marked with a dot beside it when you display the right-click menu.

**Name**

Select to set the name of the feature class or query as the map window
ToolTip.  If the format of the ToolTip matches that of the query name,
then the **Name** menu item will be marked with a dot beside it.

**Attributes**

Select to open a submenu of attribute names which are created from the
names of the displayable attributes associated with the legend entry;
then select an attribute name to be the map window ToolTip.  If the
format of the ToolTip matches that of a selected attribute, when the
**Attribute** submenu appears, the attribute found in the ToolTip will
be marked with a dot beside it noting that it is the current ToolTip
content.

**Expression**

Opens the **[Functional
Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"}** [dialog
box](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008_2
.jumptemplate target="_self"} from which you can edit the map window
ToolTip.  If the map window ToolTip is defined and it is neither the
name of the feature class or query nor the name of any displayable
attribute, then the **Expression** menu item will be marked with a dot
beside it.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The tooltip will be displayed in
rich text format, if the expression is a valid RTF string.

If no ToolTip is defined, the map window will display nothing when you
hover the cursor over a feature, and the PickQuick interface will
display a ToolTip as in previous versions of the software.

**Cut**

Deletes the selected legend entries and adds them to the internal
clipboard.  The legend entries are not removed until the **Paste**
occurs.  One or more legend entries may be selected.

**Copy**

Copies the selected entries to the internal clipboard.  One or more
legend entries may be selected.

**Paste**

Opens a submenu that allows you to paste the legend entries that have
previously been copied or cut **Into**, **Before**, or **After** the
selected legend entry.  The legend entries that have been copied or cut
previously can only be pasted within the same legend view.

**Into**

With one group legend entry selected, this command pastes the previously
cut or copied legend entries from the internal clipboard into the
selected legend entry.  If the selected legend entry is a group item,
you can also use the CTRL+V shortcut key for this action.

**Before**

With one legend entry selected, this command pastes the previously cut
or copied legend entries from the internal clipboard before the selected
legend entry.  If the selected legend entry is a leaf item, you can also
use the CTRL+V shortcut key for this action.

**After**

With one legend entry selected, this command pastes the previously cut
or copied legend entries from the internal clipboard after the selected
legend entry.

**New Group**

Creates a new group legend entry.  The new group is created at the
bottom of the legend if no item is selected, or it is created as a
sub-legend entry of a selected legend entry.  When created, the new
group title is given a default name and the title is in edit mode so
that you may edit the name.  You can drag and drop or copy and paste the
desired leaf/group legend entries into the new group.  The **New Group**
command is only available on the **Groups** tab of the legend.

**Add**

Opens the **[Add Legend
Entry](adding_a_legend_entry.htm "Adding a Legend Entry"){#h131061
.jumptemplate target="_self"}** dialog box, and lets you add legend
entries to the legend.

**Delete**

Deletes the selected legend entries.  If a group legend entry is
selected, all of the component items will be deleted regardless of
whether or not the component items are selected.  One or more legend
entries may be selected.

**Fit by Legend Entry**

Fits the contents of the selected legend entries to the map window.  If
a group legend entry is selected, the fit applies to all of the
component legend entries.  One or more legend entries may be selected.
 This menu command is only available when the legend is displayed in the
map window.

**Display Data Window**

Displays the data for the selected legend entry in a new data window.
The header of the data window grid is the name of the feature class or
query. The caption of the new data window is the legend entry title in
the case of a standard legend entry, and in the case of a sub-legend
entry for range and unique value thematics, is a combination of the
legend entry titles for the parent thematic legend entry and the
sub-legend entry. This capability is not supported for the top-level
range or unique value thematic legend entry, or for group legend entries
on the **Groups** tab. A unique incremented number is suffixed if the
window name would not otherwise be unique. One or more legend entries
may be selected. If multiple legend entries are selected, a new data
window is created for each. This menu command is only available when the
legend is displayed in the map window.

**Legend Entry Properties**

Opens the **[Legend Entry
Properties](legend_entry_properties_dialog_box.htm "Legend Entry Properties Dialog Box"){#h130974
.jumptemplate target="_self"}** dialog box, which allows you to set the
properties of the selected legend entry.

**Fit Legend**

Resizes the legend so that all legend entries are visible.  The sizing
varies with the docking state of the legend.  If the legend is floating,
the size of the map legend is adjusted to the minimum bounding box of
all legend entries.  If the legend is docked, the width of the legend is
adjusted to the minimum width of all legend entries, while the height is
always the height of the map window.  This menu command is only
available when the legend is displayed in the map window.

**Properties**

Opens the **[Legend
Properties](legend_properties_dialog_box.htm "Legend Properties Dialog Box"){#h131081
.jumptemplate target="_self"}** dialog box, which allows you to set the
properties of the legend and legend entries.
