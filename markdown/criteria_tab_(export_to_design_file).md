## Criteria Tab (Export to Design File) {#t131478 .heading2}

Select **Manage Data \> Outputs and Exports \>** **Export to \> Design
File** to open the **[Export to Design
File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473
.jumptemplate target="_self"}** dialog box and the **Criteria** tab.
 Use this tab to select the sets of features to be exported, and set set
graphic properties for each one.

### Dialog Box Options {#dialog-box-options .heading3}

**Select features to export**\
 \
Select a set of features from the treeview.\
 \
**Add**\
\
Select this button to add the selected features to the **Features to
export** grid with the assigned graphic properties.  You can add
multiple sets of features.  If you have already defined the graphic
properties for the features, the selected items will have those
properties when added to the grid.  Otherwise, these features will be
loaded with the default settings.\
 \
**Remove**\
 \
Select this button to remove any selected features from the **Features
to export** grid.\
 \
**Graphic Properties**

**Level**

Specify the value used to define the design file level. While exporting
to MicroStation V7 format, the valid values must be between 1 and 63.
 While exporting to MicroStation V8 format, this value can be either
text or integer.  The integer value must be between 0 and 2147483647,
which is considered as the level number, and the text value must not
exceed 512 characters, which is considered as the level name.  The
default value is 1.

**Color**

Specify the value of the design file color index number to be used when
writing elements to the design file.  Select the drop-down list to
select from the list of available numeric fields from the corresponding
feature.  You can either specify a number (between 0 and 255) or a field
name.  If a field name has been specified for a particular feature being
exported, the value of this field is used to set the element\'s color.
 The default value is 0.

**Weight**

Specify the value of the line weight used in the design file.  Select
the drop-down list to select from a list of available numeric fields
from the corresponding feature.  You can either specify a number
(between 0 and 31) or the field name.  If a field name has been
specified, the value of this field is used to set the weight for each
feature being exported.  The default value is 0.

**Style**

Specify the line style value of the design file. A list of the available
numeric fields from the corresponding feature is listed in the drop-down
list.  You can specify a number (between 0 and 7) or specify the field
name.  If a field name has been specified, the value of this field is
used to set the style for each feature being exported.  This property is
used for the following geometry types: line, polyline, polygon,
rectangle, and boundary.  A value of zero is always used for point and
text geometry.  The default value is 0.

**Graphic group**

Specify the graphic group number of the output design file elements. The
graphic group number is a permanent grouping of features for processing
as a single unit (similar to a select set, except that it is permanent
and you can have more than one). It is important to note that if this
value is set, the specified graphic group number is assigned to all
exported geometries. If this value is not set, the software will
automatically assign unique graphic group numbers to exported compound
geometries to allow them to retain their association in the output
design file.  The value of this field must be between 0 and 65535.  The
default value is 0.

**Fill color**

Specify the values of the design file fill color index number to be used
when writing closed elements to the design file.  A list of available
numeric fields from the corresponding feature is given in the drop-down
list.  You can specify either a number (between 0 and 255) or the field
name to fill the closed elements.  If you do not specify a value, the
elements are exported without any fill information.  If a field name has
been specified for a particular feature being exported, the value of
this field is used to set the element\'s color.  This text box is only
enabled for area features, and it is empty by default.

**Model name**

Set the model name that identifies the model in the MicroStation V8
design file to which all the selected features will be exported.  A list
of all the existing models from the selected seed file or output file in
append mode is given in the drop-down list.  This text box is only
enabled for MicroStation V8 export.  The default value is Default.

**Attributes**

Click to open the
**[Attributes](attributes_dialog_box.htm "Attributes Dialog Box"){#h131479
.jumptemplate target="_self"}** dialog box and to set attribute linkage
information to be exported.  This button is enabled for both the
MicroStation V7 and MicroStation V8 options.

**Font number**

Specify the font number value that is used in the generation of symbol
and text elements. This property is used when point, oriented point, and
text point features are exported. This option is enabled when a resource
file has been specified. When a resource file is redefined, the value of
this property is set to the number of the first font in the resource
file.

**Font name**

Displays a list of all available fonts for the selected resource font
library. This option is enabled when a resource file has been specified.

**Font symbol**

Specify the symbol number to use in the generation of symbol elements.
This option is used when point and oriented point features are exported.
This option is enabled when a resource file and either the font number
or font name has been specified. This option has a default of 0. Valid
values for symbol number are 0 through 255.

**Select**

Click to open the
**[Symbols](symbols_dialog_box.htm "Symbols Dialog Box"){#h131481
.jumptemplate target="_self"}** dialog box containing a preview of all
the symbols (0-255) from the specified font of the font resource file.
 Once you select a font symbol from the dialog box, the **Font symbol**
text box is populated with the corresponding font symbol number. This
button is enabled after the **Font number** or **Font name** fields have
been populated.

**Text width**

Specify the width of text characters and symbols to be used when
constructing text or symbol elements. This field is defined in decimal
master design file units. That is, it is scaled by the number of
positional and sub-units defined in the seed file. This option is
enabled when a resource file and either the font name or font number has
been specified. This option has a default of 1.

**Text height**

Specify the text or symbol height to be used when constructing text or
symbol elements. This field is defined in decimal master design file
units. That is, it is scaled by the number of positional and sub-units
defined in the seed file. This option is enabled when a resource file
and either the font name or font number has been specified. This option
has a default of 1.

**Cell name**

Select a cell name from the drop-down list of all the cell names from
the specified cell library file and the output file/seed file.  Select
any one from the list to export the point geometry as a cell (shared
cell).

**Cell scale**

Enter a scaling value, which can be any positive number that is greater
than or equal to 0.0001.  The scaling value along with the orientation
of the point geometry is applied on the cell (shared cell) specified
while exporting the point features.  The default value is 1.0.

**Features to export**

This read-only grid lists all sets of features added using the **Add**
button, along with all the assigned graphic properties. You may select a
row to remove it.  The grid reflects the current state of
features-to-property associations.  To modify the properties for any of
the sets of features already added to the grid, you must select it under
the treeview control and modify as necessary.  The modified properties
are automatically updated in the grid.  If a row in the grid is
selected, the associated entry in the treeview control is selected and
checked, the tree is expanded accordingly, and the edit controls in the
graphic properties frame are populated. Selection of multiple rows in
the grid results in the selecting and checking of the single feature
associated with the \"arrow\" in the grid, and population of the edit
controls accordingly.  Graphic properties for previously defined sets of
features are retained, however, so that you do not have to redefine them
if you add them to the grid again.

**Save As**

Click to open the **[Save
As](save_as_common_dialog_box.htm "Save As (Common) Dialog Box"){#h130906
.jumptemplate target="_self"}** dialog box and to save the contents of
the **Features to export** grid to a settings file. You can enter a file
name or select a file name to be used for output.  The default folder is
the \\Warehouse Files location of the software.  If you change this
location either during a **Load** or a **Save As** operation, the new
folder is remembered the next time during a session.  If an existing
settings file is selected, you are prompted to overwrite or append and
update.  All the settings are saved in an XML file with an extension of
*.xml*.  This button is enabled only if there are entries in the
**Features to export** grid.

**Load**

Click to open the **[Open
File](open_common_dialog_box.htm "Open (Common) Dialog Box"){#h131483
.jumptemplate target="_self"}** dialog box and to load the contents of
the settings file.  By default the dialog box points to the Warehouse
Files location of the software.  If you change this location either
during a **Load** or **Save As** operation, the new folder is remembered
the next time during a session.  Once the specified file is loaded, the
grid is cleared and style definitions for matching features, if any,
will be added to the grid.

**Apply**

Click to export all the features from the **Features to export** grid
with all the settings available in the grid.
