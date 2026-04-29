### Geometry Definition - Point {#t121603 .heading3}

The **Geometry Definition** panel consists of two variations, based on
the geometry type given in the **File Type Definition** panel. These
panels display all the data fields for the first occurring coordinate
row only. Each of the coordinate data fields can be selected, and you
can set appropriate coordinate attributes (X,Y, Z).  Note that the
**Geometry Definition** panel is not opened if the geometry type is
chosen as "None" in the first panel -- **File Type Definition**.

![](o121604.png){#f121604 .hgdalloutputslinkedgeomediatemplate
height="425" width="672" vspace="0" hspace="0" align="bottom"
border="0"}

If no sample data file was selected in the first panel and if the data
was chosen to be of type **Delimited**, the number of fields is fixed to
20 in this panel.

You can navigate across different columns of the preview pane and click
the **Set from Preview** to set the column numbers for the following
geometry properties:

- X / Lon / E-W Axis
- Y / Lat / N-S Axis
- Z / Height
- Orientation
- Skip

For the geometry information, the X, Y, and Z fields have to be set
appropriately. The  X and Y fields are mandatory. Their default column
numbers are 1 and 2, respectively. If the geometry type is Point and if
the input data has orientation information, the field **Orientation**
must be set appropriately. The rest of the fields must be designated
with "Skip" as the column name.

**Set From Preview -** When clicked, the selected column number is
obtained from the preview and substituted in the keyin control
associated with the coordinate column. You can reset the Z and
**Orientation** columns to skip by deleting the number in the respective
text box.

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
| [Non Uniform Row                                                      |
| Definition](non_uniform_row_definition.htm){target="_self"}           |
|                                                                       |
| [Fixed Width Data                                                     |
| Definition](fixed_width_data_definition.htm){target="_self"}          |
|                                                                       |
| [Delimited Data                                                       |
| Definition](delimited_data_definition.htm){target="_self"}            |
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
