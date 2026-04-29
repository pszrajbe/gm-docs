## General Tab (Export to Design File) {#t131476 .heading2}

Select **Manage Data \> Outputs and Exports \> Export to \> Design
File** to open the **[Export to Design
File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473
.jumptemplate target="_self"}** dialog box and the General tab.  Use
this tab to set specify options for all the features to be exported.

**[Export to Design
File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473_2
.jumptemplate target="_self"}** dialog box and the **General** tab.  Use
this tab to set command data to all the feature classes to be exported.

### Dialog Box Options {#dialog-box-options .heading3}

**Export format**

Choose from either the **MicroStation V7** option or the **MicroStation
V8** option.  The format you choose will apply to all the feature
classes/queries to be exported.  The default option is **MicroStation
V7**.

**Output file options**

Select whether to use the feature class name or query name as the output
design file name for the exported features, or, to export all features
to a single design file. 

**Use feature class or query name as output design file name**

When this option is selected, the associated text box will be labeled
**Folder**, and the associated **Browse** dialog box will browse for a
folder with the caption of **Browse For Folder**.

**Output all features to a single design file**

When this option is selected, the associated text box will be labeled
**File name** and the default file name will be *Export.dgn*. The
**Browse** dialog box will browse for a file name with the caption of
**Browse For Folder**.

**Folder/File name**

Contains the name of the output folder or file.

**Browse**

Click this button to open the **Browse** dialog box and to select the
folder or file for output.

**Append to existing design file**

Check to append all the existing files.  If this check box is not
checked, the existing files are overwritten.

**Graphic seed file name**

Specify the name and complete path of the seed file to be used in the
creation of the output design file, which provides the coordinate system
for the output files. You must provide the complete path to the seed
file.  Type the name, or select one using the **Browse** button. This
option is used when a new output design file is generated to build the
required design file header elements. You may elect to have additional
data in the seed design that will be copied into the output file. In the
case of MicroStation V7 format, the double precision floating-point
representations of values are stored in the target design file as design
file positional units.  The default seed file the first time you run the
command is *seedgeo.dgn* for MicroStation V7 (a 2-D Geographic file
using the WGS84 geodetic datum, which is delivered with the product
along with three other seed files), and *seedgeo_v8.dgn* for
MicroStation V8.

**Resource file name**

Specify the name of the MicroStation font resource file to use in
generating symbol and text elements. Type the name, or select one using
the **Browse** button. A resource file must be specified when you export
point or text geometry.  The **Font number**, **Font name**, and
**Symbol** fields on the
**[Criteria](criteria_tab_(export_to_design_file).htm "Criteria Tab (Export to Design File)"){#h131477
.jumptemplate target="_self"}** tab are enabled only if a valid file is
entered in this text box.  The default resource file is the font
resource file, *font.rsc* (delivered with the product).

**Cell library name**

Specify the cell library name in order to export points as cells.  Type
the name, or select one using the **Browse** button.  The associated
browse dialog box is named **Select a Cell Library File**. If the export
format is MicroStation V7, the browse dialog box has the file filters
**Cell Library File (\*.cel)** and **All Files (\*.\*)**. If the export
format is MicroStation V8, the browse dialog box has the file filters
**Cell Library File (\*.cel)**, **MicroStation V8 Design File
(\*.dgn)**, and **All Files (\*.\*)**. If the seed file is 2-D, the cell
library must also be 2-D.  In the case of 3-D seed files, both 2-D and
3-D cell files can be used.\
 
