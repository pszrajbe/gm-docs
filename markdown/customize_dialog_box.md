## Customize Ribbon Dialog Box {#t131434 .heading2}

The **Customize Ribbon** dialog box lets you add and remove custom tabs
and groups, rename custom tabs and groups, hide any tab, change tab
order, import/export capability, and reset the ribbon interface to
default settings. See the [Customizing the Ribbon
Interface](131420.htm "Customizing the Ribbon Interface"){#h541275
.jumptemplate target="_self"} topic for a list of customization rules
and limitations and for customizing workflows.

Selecting ![Application button](o441016.png){#f441016
.hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
hspace="0" align="bottom" border="0"} **\> Customize \> Customize
Ribbon** or selecting Customize Ribbon from the right-click ribbon menu
opens this dialog box. The dialog box contains a drop-down list of
available tabs; a command list for the chosen tab; a tree-view showing
the current ribbon tabs, groups, and commands; and several command
buttons to support customization.

### Dialog Box Options {#dialog-box-options .heading3}

**Choose commands from**

Displays a list with the names of the ribbons for you to customize.

Displays all the available tabs from which commands can be chosen. The
selected entry will have its commands listed in the left list view
window. When started, the first entry in the drop-down list will be
shown as selected.

*Left List View Window*

Displays a list of commands and command groups from the tab chosen in
the **Choose commands from** drop-down list. You can add these commands
to custom groups in the right list view window by selecting a command or
command group and clicking the **Add \> \>** button or by double
clicking the command.

*Right Treeview Window*

Displays a treeview showing the current ribbon layout in a hierarchical
manner. Tabs can be hidden by unchecking their checkboxes, and a
right-click menu lets you perform many of the commands available as
buttons below this window.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Small arrows appear at the right
side of both windows identify group commands. Menu and split buttons
have the small arrows.

*Right-click Menu*

![rightclickmenu](o544827.png){#f544827
.hgdalloutputslinkedgeomediatemplate height="176" width="175" vspace="0"
hspace="0" align="bottom" border="0"}

Displays when you right click a tab name in the right treeview window.
When you right click a custom command or any group, the right-click menu
is the same as in the above example but without the **Show Tab**
command. Enabling conditions vary based on selection.

**Add \> \>**

Adds a command selected in left list view window to the selected custom
group in the right treeview window. Attempting to add a command with
anything other than a custom group selected in the right tree-view
results in an error message being displayed

**\<\< Remove**

Removes a custom tab, custom group, or custom command selected in the
right treeview window from the right treeview window. Default tabs,
groups, and commands cannot be removed, but default tabs can be hidden.

**Move Up/Down Arrows buttons**

Move the selected tab, group, or command up or down in the right
treeview window.

**New Tab**

Adds a new custom tab and new custom group immediately after the
selected tab in the right treeview window. If the *Main Tabs* item is
selected, the new tab is appended to the end of the treeview; it does
not appear as the first tab in the treeview.

**New Group**

Adds a new custom group to the selected custom tab in the right treeview
window. The new group is added immediately after the selected group in
the right treeview. If the custom tab name is selected and **New Group**
is clicked, the group appears as the last group in the tab.

**Rename**

Renames a custom tab or custom group on the **Rename** dialog box. You
must type a unique name in the **Display name** field when naming custom
tabs and groups. Group names need only be unique within tabs.

**Customizations:**

**Reset All**

Removes any ribbon customizations from GeoMedia Desktop, returning the
ribbon to its default state. A message box prompts you to confirm your
decision so that accidental resets do not occur.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom"
border="0"}The ribbon is reset to the default settings immediately after
you click **Yes** on the confirmation dialog box. Clicking **Cancel** on
the **Customize Ribbon** dialog box will *not* undo the **Reset All**
action.

**Import**

Opens a standard **File Open** dialog box when the **Import** command is
started, which lets you import a ribbon customization configuration from
an XML document. The configuration XML can be from an earlier
configuration exported from the same machine or a customization
configuration exported from another machine.

**Export**

Opens a standard **File Save** dialog box when the **Export** command is
started, which lets you export a ribbon customization configuration to
an XML document. The configuration XML can serve as a backup to the
current ribbon configuration or exported to additional machines.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **File Save** dialog box
defaults to the current user's **My Documents** folder.

**OK**

Saves changes made in the current session of the **Customize Ribbon**
dialog box, and closes the dialog window.

**Cancel**

Closes the **Customize Ribbon** dialog box without saving changes.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Changes made with **Import** and
**Reset All** cannot be undone through the **Cancel** button.

**Show Tab** (right-click menu)

Shows or hides default or custom tabs. The check box next to the tab
name in the right treeview offers the same functionality.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The show/hide behavior for the
**Table**, **Cadastral**, and **Advanced** tabs acts independently from
the **Customize Ribbon** dialog box and cannot be changed with the
**Show Tab** command.
