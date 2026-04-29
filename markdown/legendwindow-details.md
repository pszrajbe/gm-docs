##### Legend Window {#t367154 .heading5}

### Overview {#overview .heading3}

The Legend window displays legend entries, one for each
[zone](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate
target="_self"} or group of zones in the grid layer. A color element
ties the information in a legend entry to the corresponding zone color
in the grid layer.

Use the Legend window to change the color of individual zones or to
specify a color sequence for a range of zones. Differentiation by color
simplifies recognition of existing spatial relationships and patterns in
grid layers.

The Legend window can also be used to temporarily group zone values for
visualization purposes.

You can also save and load legend schema files on this window.  Legend
schema files allow you to save legend color information and associated
element information to an XML file. These files can be used as
intermediate files and imported into other programs such as Microsoft
Excel, or loaded into Grid Analysis and used to change only the color
scheme and text elements of an existing Grid Analysis layer.

![](o367672.png){#f367672 .hgdalloutputslinkedgeomediatemplate
height="297" width="489" vspace="0" hspace="0" align="bottom"
border="0"}

## Legend Elements {#legend-elements .heading2}

+-----------------------------------+---------------------------------------------------------------+
| Entry Name                        | Description                                                   |
+-----------------------------------+---------------------------------------------------------------+
| **Color**                         | This colored rectangle ties the legend entry to its           |
|                                   | associated zone in a grid layer.                              |
+-----------------------------------+---------------------------------------------------------------+
| **Value**                         | This element shows the value, either [fixed                   |
|                                   | point](glossary.htm#o368992 "Fixed-Point Number"){#h369053    |
|                                   | .jumptemplate target="_self"} or [floating                    |
|                                   | point](glossary.htm#o368993 "Floating-Point Number"){#h369054 |
|                                   | .jumptemplate target="_self"}, stored in the cells of the     |
|                                   | grid layer.                                                   |
+-----------------------------------+---------------------------------------------------------------+
| **Area**                          | Area denotes the number of cells (cell count or area) per     |
|                                   | zone in the grid layer. Area can be expressed in cells,       |
|                                   | square centimeters, square inches, square meters, square      |
|                                   | feet, square kilometers, square miles, hectares or acres.     |
|                                   |                                                               |
|                                   | This element is meaningful only for cells representing        |
|                                   | two-dimensional space, or when a cell count is needed. Cell   |
|                                   | area has no meaning for grid layers of nominal data. For      |
|                                   | example, if the grid layer shows point data, such as the      |
|                                   | locations of hydroelectric towers in the county, then the     |
|                                   | concept of area bears no relationship to the type of data.    |
+-----------------------------------+---------------------------------------------------------------+
| **Percentage**                    | The percentage element shows the relative percentage of the   |
|                                   | grid layer occupied by each zone.                             |
+-----------------------------------+---------------------------------------------------------------+
| **Text**                          | The text element is a description for the zone, created       |
|                                   | either by the user or by the program during certain grid      |
|                                   | layer commands - for example,                                 |
|                                   | [Aspect](aspect-details.htm "Aspect"){#h367578 .jumptemplate  |
|                                   | target="_self"}. To enter text, click in this field and begin |
|                                   | typing.                                                       |
+-----------------------------------+---------------------------------------------------------------+
| **Load**                          | This button loads Grid Analysis based XML legend schema       |
|                                   | files. Loading a preexisting file updates the current legend  |
|                                   | to match the contents of the selected XML file.               |
|                                   |                                                               |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381              |
|                                   | .sgialloutputslinkedimaginetemplate height="40" width="40"    |
|                                   | vspace="0" hspace="0" align="bottom" border="0"} Only legend  |
|                                   | entry values that match those in the XML file will be updated |
|                                   | with either a new color and/or new text. Values in the XML    |
|                                   | file that do NOT match values in the existing legend will not |
|                                   | be updated.                                                   |
|                                   |                                                               |
|                                   | When the button is selected, a standard open dialog is        |
|                                   | displayed.  The initial file location is based on the         |
|                                   | GeoWorkspace files setting on the File Locations tab of the   |
|                                   | Options dialog box in GeoMedia Desktop.  This allows you to   |
|                                   | select the path and file to load.  If the selected file is    |
|                                   | not a valid Grid Analysis legend configuration XML file, then |
|                                   | the following error message will be displayed:  The selected  |
|                                   | file is not a valid Grid Analysis legend configuration XML    |
|                                   | file.                                                         |
+-----------------------------------+---------------------------------------------------------------+
| **Save As**                       | Click **Save As** to save legend schema files.  Legend schema |
|                                   | files allow users to save legend color information and        |
|                                   | associated element information to an XML file. These files    |
|                                   | can be used as intermediate files and imported into other     |
|                                   | programs such as Microsoft Excel or loaded into Grid Analysis |
|                                   | and used to change color scheme and text elements of an       |
|                                   | existing Grid Analysis layer.                                 |
|                                   |                                                               |
|                                   | When the button is selected, a standard save dialog is        |
|                                   | displayed.  The initial file location is based on the         |
|                                   | GeoWorkspace files setting on the File Locations tab of the   |
|                                   | Options dialog box in GeoMedia Desktop.  This allows you to   |
|                                   | select the path and file to which to save.                    |
+-----------------------------------+---------------------------------------------------------------+

[]{#o371831}

###### Legend Formatting Options {#t371831 .heading6}

- [Formatting Legend
  Elements](formatinglegend-details.htm "Formating Legend Entries"){#h371334
  .jumptemplate target="_self"}
- [Applying color sequences to legend
  entries](colorsequence-details.htm "Applying Color Sequences"){#h367654
  .jumptemplate target="_self"}
- [Grouping legend
  entries](groupingentries-details.htm "Grouping Legend Entries"){#h367623
  .jumptemplate target="_self"}
- [Changing legend entry
  value(s)](changelegendvalue-details.htm "Changing Legend Entry Values"){#h367673
  .jumptemplate target="_self"}
- [Changing legend entry
  color(s)](changelegendcolor-details.htm "Changing Legend Entry Color"){#h367653
  .jumptemplate target="_self"}
- [Importing a Legend schema file (update legend
  colors)](importingalegendschemafile.htm "Importing a Legend Schema File"){#h367655
  .jumptemplate target="_self"}
- [Exporting a Legend schema
  file](exportingalegendschemafile.htm "Exporting a Legend Schema File"){#h367674
  .jumptemplate target="_self"}
- [Importing a Legend schema file into
  Excel](importingalegendschemafileintoexcel.htm "Importing a Legend Schema File into Excel"){#h367675
  .jumptemplate target="_self"}
