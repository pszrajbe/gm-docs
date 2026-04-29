### Non Uniform Row Definition {#t121596 .heading3}

If the **Non-uniform** option in the **File Type Definition** dialog is
selected, the **Non-uniform Row Definition** dialog opens to define the
non-uniform data.

![](o121597.png){#f121597 .hgdalloutputslinkedgeomediatemplate
height="425" width="672" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Options {#dialog-options .heading3}

**Include** - Select one of the following:

**All rows** - All rows are included (default). When selected, all the
rows are displayed in the preview window.

**Rows that start with** - In the text box, specify that only those rows
that start with this value are shown in the preview window. Accepts up
to 10 characters.

**Rows that contain** - In the text box, specify that only those rows
that contain this value are shown in the preview window. Accepts up to
10 characters.

**Each row contains** - Select one of the following:

**Single coordinate** - Each row contains a single coordinate (default).

**Multiple coordinates -** Input data file has multiple coordinates per
row.

If the input data file is non-graphic, that is, the geometry type is
**None**, then both options are disabled.

**Number of attribute rows** - Specify the number of rows the attribute
information is spread over. Set this when the input data file has the
attribute information in a different row than the coordinate
information.

\'n' indicates that the attribute information is spread over 'n' rows
and the coordinate information starts at row 'n+1'. The default value is
zero.

**Area Hole Marker** - Separates boundary geometry exteriors and holes
for area features. Enabled only when the geometry type is set as
**Area** in the first panel.

**Coordinate count precedes the coordinates** - Specify if the data
contains "Number of Coordinates value" (NOC) or not. If present, the
"Number of coordinates" value should always precede the coordinates. The
control is mutually exclusive with the **End of Coordinate marker**.

**End of Coordinates marker** - Specify the **End of Coordinates
marker** in the text box (maximum 10 characters). Enabled only when
there is single coordinate information per row in the input data file.
When **Multiple coordinates** option is selected, these controls are
disabled.

**Number of Coordinates value** specifies the total number of
coordinates per record (say a boundary, including the coordinates of the
exterior polygon and the interior polygon). The **End of Coordinates
marker** specifies the end of the coordinate information. Further
information beyond the **End of Coordinates marker** is not read.

**Area hole marker**, **Coordinate count precedes the coordinates**, and
**End of coordinates marker** are enabled only if set to single
coordinate per row.

All the options in this panel except **Include** frame are disabled if
**None** is the geometry type in the first panel (**File Type
Definition** dialog).

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Text File Server Format File                  |
| Utility](121582.htm){target="_self"}                                  |
|                                                                       |
| [Introduction](introduction.htm){target="_self"}                      |
|                                                                       |
| [Workflow](workflow.htm){target="_self"}                              |
|                                                                       |
| [File Type Definition](file_type_definition.htm){target="_self"}      |
|                                                                       |
| [Fixed Width Data                                                     |
| Definition](fixed_width_data_definition.htm){target="_self"}          |
|                                                                       |
| [Delimited Data                                                       |
| Definition](delimited_data_definition.htm){target="_self"}            |
|                                                                       |
| [Geometry Definition -                                                |
| Point](geometry_definition_point.htm){target="_self"}                 |
|                                                                       |
| [Geometry Definition - Line and                                       |
| Area](geometry_definition_-_line_and_area.htm){target="_self"}        |
|                                                                       |
| [Attribute Definition](attribute_definition.htm){target="_self"}      |
|                                                                       |
| [About Hexagon](573725_8.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_7.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
