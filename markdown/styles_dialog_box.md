## Styles Dialog Box {#t131040 .heading2}

The **Styles** dialog box is the main tool for the management of named
style definitions stored within a GeoWorkspace.  This resizable dialog
box is accessed by selecting **Home \>** **Legend \> Styles**.  This
dialog box allows you to create, preview, delete, and rename styles, as
well as to alter style properties.  You can also organize styles into
folders and browse styles, including sorting and filtering by various
style characteristics.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can incorporate 5.2 version
GeoMedia Style Files (**.***gsd*) into the GeoWorkspace by dragging them
from Windows Explorer into the **Styles list** field.

### Dialog Box Options {#dialog-box-options .heading3}

**Toolbar**

The **Styles** dialog box contains a toolbar for easy access to the main
dialog functions.

**New**

Displays a pull-down menu allowing you to select a folder or style type
(point, line, area, compound, image, text, or fill).

**Cut**

Allows you to cut a selected style from the **Styles list** field.

**Copy**

Allows you to copy a selected style in the **Styles list** field.

**Paste**

Allows you to paste a selected style into the **Styles list** field.

**Properties**

Opens the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box, from which you can view or
edit all the properties of the selected style rather than just the
common properties listed on the **Styles** dialog box.

**Delete**

Allows you to delete a selected style from the **Styles list** field.

**Folders**

Toggles between the display of a **Folders** treeview on the dialog box.
 When pressed, the **Folders** treeview is displayed.

**View**

Displays a pull-down menu that allows you to select the view style for
the **Styles list** field.  You can show the styles in the list by
**Details**, **List**, or **Icons**.

**Up**

Changes the current folder to move one level up in the style folders
hierarchy.

**Units**

Displays the **Style Units** dialog box, which allows you to set the
measurement units for specifying various style properties of the
selected style.

**Folders**

Displays the hierarchy of style folders stored in the GeoWorkspace.
 When a folder is selected, the available styles contained in that
folder appear in the **Styles list**.  The **Folders** pane can be
displayed or hidden by toggling the **Folders** button on the toolbar.

Pop-up Menu

A pop-up menu appears when you right click on a folder, from which you
can **Rename**, **Cut**, **Copy**, **Paste**, or **Delete** the selected
folder, **Show Subfolder Contents**, or create a **New Folder** (a
subfolder under the current folder).

The pop-up menu also contains the following commands:

**Export to \>**

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Image styles are not supported.
Styles that use a symbol renderer other than SVG are converted to the
predefined filled circle style.

**ERDAS APOLLO Style Definition**

Exports all named styles under the selected folder and subfolders as
ERDAS APOLLO style definition *.xml* files. You provide the target
folder to export to through the **Browse For Folder** dialog box. If
there is only one style to export, you provide the target filename
through the **Save Style Definition As** dialog box, which displays a
file filter of **ERDAS APOLLO Style Definition Files (\*.xml)** along
with the **All Files (\*.\*)** filter.

**GeoMedia Smart Client Style Definition**

Exports all named styles under the selected folder and subfolders as
GeoMedia Smart Client style definition *.xml* files. You provide the
target folder to export to through the **Browse For Folder** dialog box.
If there is only one style to export, you provide the target filename
through the **Save Style Definition As** dialog box, which displays a
file filter of **GeoMedia Smart Client Style Definition Files (\*.xml)**
along with the **All Files (\*.\*)** filter.

**Import from \>**

**ERDAS APOLLO Style Definition**

Imports selected ERDAS APOLLO Style Definition *.xml* files and copies
them as named styles to the currently selected style folder. You provide
the source files through the **Import ERDAS APOLLO Style Definition
Files** dialog box, which displays a file filter of **ERDAS APOLLO Style
Definition Files (\*.xml)** along with the **All Files (\*.\*)** filter
that allows selection of one or more files from a single folder.

**GeoMedia Smart Client Style Definition**

Imports selected GeoMedia Smart Client Style Definition *.xml* files and
copies them as named styles to the currently selected style folder. You
provide the source files through the **Import GeoMedia Smart Client
Style Definition Files** and a file filter of **GeoMedia Smart Client
Style Definition Files (\*.xml)** along with the **All Files (\*.\*)**
filter that allows selection of one or more files from a single folder.

**OGC SLD/SE Style Definition**

Imports selected OGC SLD/SE Style Definition *.xml* files and copies
them as named styles to the currently selected style folder. You provide
the source files through the **Import OGC SLD/SE Style Definition
Files** and a file filter of **OGC SLD/SE Style Definition Files
(\*.xml)** along with the **All Files (\*.\*)** filter that allows
selection of one or more files from a single folder. For each SE file, a
single style is imported. For each SLD file, multiple styles may be
imported.

**Path**

A drop-down list that displays the paths of up to ten style folders that
were most recently set as current folders.  Select an item from the
drop-down list to reset it as the current folder.

**Show**

A drop-down list that allows you to filter styles displayed in the
**Styles list** field based on style class (point styles, area styles,
image styles, and so forth). You may also choose to display all styles.

**Styles list**

Displays the styles contained in the current folder.

**Properties**

Displays the common properties of a selected style for easy editing.  To
see all of the properties for a style, highlight the style in the
**Styles list**; then click the **Properties** button to open the
**[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998_2
.jumptemplate target="_self"}** dialog box.

**Style Preview**

Displays a sample image of the currently selected style.  The **Style
Preview** has a toolbar with the following buttons:

**Magnify**

Click to open a pull-down menu from which you can select a magnification
factor (50%, 100%, 200%, and so forth).

**Background Color**

Click to open a pop-up menu from which you can select a different
background color for the preview area.  The default background color is
light gray.  Select **More Colors** to open the
**[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box, which gives you more options
for selecting a color.

**Show Origin**

Click to display or hide the origin location for point and text styles
using a crosshair.  This button is enabled only if a point, text, or
compound style is displayed in the **Style Preview**.  The default
setting for **Show Origin** is off.  The origin is visualized in the
exact center of the preview image.

**Select Sample Line Shape**

Click to open a drop-down list of line geometries.  The default setting
for the preview is a zigzag line.  This button is enabled only if a
linear type style is displayed in the **Style Preview**.

**Select Sample Area Shape**

Click to open a drop-down list of area geometries.  The default setting
for the preview is a rectangle.  This button is enabled only if an area
style type is displayed in the **Style Preview**.
