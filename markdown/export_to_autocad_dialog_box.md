## Export to AutoCAD Dialog Box {#t131468 .heading2}

Select **Manage Data \> Outputs and Exports [\> Export to \>
AutoCAD](exporting_data_to_autocad.htm "Exporting Data to AutoCAD"){#h131469
.jumptemplate target="_self"}** to open the **Export to AutoCAD** dialog
box. This dialog box lets you select the feature class or query to
export, layer name and visibility parameters, the file into which the
data will be exported, the export options, and the graphic properties of
the output geometry.

### Dialog Box Options {#dialog-box-options .heading3}

**Features to export**\
 \
Specify the feature class or query to be exported to a *.dwg* or *.dxf*
file. When first started, this field is empty, but in subsequent
invocations, it will contain the name of the last feature class or query
that was exported.\
 \
**Output file name**\
 \
Specify the name of the output *.dxf* or *.dwg* file to which the
features will be exported. Type the name or select one using the
**Browse** button. You may enter a new or existing filename.\
  \
**Output file version**

Specify an AutoCAD version for the output file using the drop-down list.
The default option is **AutoCAD 2018**. This field is enabled after you
select a feature class from the **Features to export** field. It is not
enabled if the **Output file mode** is **Append**.

**Output file type**\
 \
Select the option beside the appropriate output file type: **ASCII
DXF**, **Binary DXF**, or **DWG**. The default output file type is
**ASCII DXF**.\
 \
**Output file mode**

**Append**

If an existing file is chosen in the **Output file name** field, this
option is selected by default indicating that the export will append to
the existing file.

**New file/Overwrite**

If an existing file is chosen in the **Output file name** field, select
this option to specify that the export will overwrite an existing file.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If a new file is chosen, these
options are disabled and **New file/Overwrite** is selected by default.

**Export attributes**

Allows you to export the attributes of the selected feature class or
query as extended data or as block attributes. By default, the command
does not export attribute data.

**As extended data**

Select to specify that the attribute information is to be exported as
extended data.  When selected, the command exports attribute information
in the input feature class or query as extended data to the
corresponding entity in output DXF/DWG file.

**As block attributes**

Select to specify that the attribute information is to be exported as
block attributes.  When selected, the command exports attribute
information in the input feature class or query as block attributes, and
all the geometries (of any type) will be exported as BLOCKs to the
output DXF/DWG file.

**As database linkages**

Select to specify that the attribute information is to be exported as
database linkages.  When selected, the command exports only the linkage
information to the output drawing file, and not the actual attribute
data.  The command uses the values set in the **[Linkage
Details](linkage_details_dialog_box.htm "Linkage Details Dialog Box"){#h131470
.jumptemplate target="_self"}** dialog box to write the linkage
information.

**Linkage Details**

Select to open the **Linkage Details** dialog box in order to specify
linkage details for writing attribute information to the drawing file.
 This button is enabled only when the **database linkages** option has
been selected.

**Layer properties**

**Layer name**

Specify a layer name. Enter a name, or if an existing *.dxf* or *.dwg*
is selected for output, select an existing layer name from the drop-down
list.

**Attribute name**

Specify an attribute name.  Enter a name, or select a name from the
drop-down list.  This text box is enabled only when the layer name is
specified as **By attribute**.  When a field from the input record set
is specified, the corresponding field value is used as the layer name
while exporting the record.  If the corresponding field value contains
more than 26 characters, the field value is truncated to 26 characters
to make a layer name.  If the corresponding field value is Null, the
feature is placed on the layer by the name *GeoMediaExportUnassigned*.

**Layer on**

Click to specify that the layer is on or off. By default, the layer is
on (check box is selected). If an existing layer name from an existing
output file is selected, then this check box is checked or unchecked
accordingly.

**Layer frozen**

Click to specify whether or not the layer is frozen. By default, the
layer is not frozen. If an existing layer name from an existing output
file is selected, then this check box is checked or unchecked
accordingly.

**Layer locked**

Click to specify that the layer is locked or unlocked. By default, the
layer is unlocked. If an existing layer name from an existing output
file is selected, then this check box is checked or unchecked
accordingly.

**Graphic properties**

**Line type file name**

Select the AutoCAD line type file (*.lin*), which is used to specify the
line type names that will be available in the **Line type name**
drop-down list. Type the file name or select one using the **Browse**
button. By default, all graphic elements with a line style of
**CONTINUOUS** are exported.

**Line type name**

Displays the default line type name: **CONTINUOUS**. Use the default
line type or select a line type from the drop-down list.

**Color**

Enter the color for the graphic objects. (Integer values from 1 to 255
are valid.) The default color value is 7 (representing a white color in
AutoCAD).

**Line width**

Enter the line width. (Numeric values from 0 to 1.55 are valid.) The
default value is 0.

**Thickness**

Enter the line thickness.  (Any positive value is allowed.)  The default
value is 0.

**Text Properties**

**Text style name**

If an existing output file is chosen, this text box displays all the
text style names available in the output file. Select a text style name
for exporting text features from the drop-down list. If a new output
file is specified, the default text style name is displayed.

**Text font name**

Specify the font name for exporting text features. If an existing output
file is specified, this text box displays the available text font name
that corresponds to a specified text style name. The default text font
name is TXT.SHX.

**Text color**

Enter the color for the text. (Integer values from 1 to 255 are valid.)
The default color value is 7 (representing a white color in AutoCAD).

**Text height**

Enter the character height. Any numeric value is valid and the default
value is based on the selected text style name. The value specified in
this field is assumed to be in active drawing units of the output *.dxf*
or *.dwg* file. The default text height is 2.5.

**Export point as block reference**\
 \
Allows you to specify the block drawing file name, block name, and the
block scale factor to export point features as block references. This
frame is enabled only when a point feature class/query is selected.

**Block drawing file name**

Specify the AutoCAD drawing file (*.dwg/dxf*) to be used for populating
the **Block name** text box.  Type the file name or select one using the
**Browse** button.  By default block drawing file name is empty.

**Block name**

Select a block name from the drop-down list which shows all the block
names available in the specified block drawing file and the output file
(in append mode) and a block name *\<Block drawing file
name\>\_EntireFile* represents entire drawing file as a single block.

**Block scale**

Type any positive value.  This scaling value along with the orientation
of the point geometry will be applied on the block specified while
exporting the point features.  The default value is 1.0.

**Export options**

Select to specify whether or not to export 3-D or 2-D features. This
check box is unchecked by default, indicating that features will be
exported as 2-D only.
