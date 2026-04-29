### File Type Definition {#t121594 .heading3}

The geometry type of the feature class has to be set in this panel. This
panel displays in the preview window as it is. Also, the data type
(delimited or fixed-width) and the row format (uniform or non-uniform)
has to be set. The information given in this panel is used by the
utility to open the next panels.

![](o121595.png){#f121595 .hgdalloutputslinkedgeomediatemplate
height="425" width="672" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Options {#dialog-options .heading3}

**Column format** - Select one of the following:

**Delimited** - Characters such as commas separate each field

**Fixed- width** - Fields are aligned in columns

**Combination** - Attributes are delimited and coordinates are
fixed-width

**Row format** - Select one of the following:

**Uniform** - Every row in the data file has the same data format.

**Non- uniform** - May contain different types of data. For example,
each row can contain varying number of vertices (coordinates) for a Line
geometry feature. 

**Geometry type** - Specify the geometry type of the feature class. Only
one feature class per file is supported. The geometry type can be one of
the following:

- Point
- Line
- Area
- None (None means that only attribute data without any geometry
  information is read by the data server.)

**Sample text file -** Enter the sample data filename, or click Browse
button to browse for the input file. If you enter the sample data
filename, the preview window displays a preview of the input data file.
This control is optional in this panel.

**Text encoding -** Specify the text encoding for the input text file.
However, if the input file contains BOM (Byte Order Mark), the text
encoding setting in the .TFD file is overwritten by BOM text encoding.
The list contains the following values:

- ANSI (default)
- UTF-8
- UTF-16
- UTF-16BE

**Start row -** Specify the starting row number. This indicates the row
number from which the data has to be imported. All the data in the rows
before this number are ignored. The default is 1. Any different row
number can be entered. This helps in avoiding any header information or
comment rows. You can select a row in the preview window to identify the
starting row. By default, the first row is selected and is highlighted.

**Set From Preview -** Selected row number is obtained from the preview
and substituted in the keyin control associated with **Start row**.
Enabled when a sample text file has been loaded and a row in the preview
has been selected.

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
| [Non Uniform Row                                                      |
| Definition](non_uniform_row_definition.htm){target="_self"}           |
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
