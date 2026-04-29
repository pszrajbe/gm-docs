### Delimited Data Definition {#t121601 .heading3}

If the data is delimited, the delimiter(s) used to separate the fields
in the data file are selected in this panel. All the controls are
enabled in this panel. If the column format is of type **Combination,**
the delimiter(s) used to separate the attributes in the data file have
to be chosen in this panel, and only the **Delimiters** frame controls
are enabled.

![](o121602.png){#f121602 .hgdalloutputslinkedgeomediatemplate
height="425" width="672" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Options {#dialog-options .heading3}

**Delimiters -** Identify the delimiters in your input file:

**Tab** (default)

**Space**

**Semicolon**

**Comma**

**Other**

**Treat consecutive delimiters as one** - Check to specify that
consecutive delimiters are to be treated as a single delimiter. Default
is unchecked.

**Text enclosed by -** Specify the text qualifier. Values are single
quote (') and double quote ("), or you can enter a value.

The text qualifier specifies that the text strings in a delimited file
are to be read with the given qualifier. For example, if the data is
delimited by space and if the row has data such as "This is a text
string", specifying the quotation mark (") as the text qualifier allows
the text to be read as a single column instead of five columns.

**Start of row column** -Specify the point in the row from where the
data is read. For example, if all the rows in the data start with a line
qualifier, this can be set to ignore the first few characters in every
row while reading the data. Default is 1.

**Start of field column** - Specify the point in each field from where
the data has to be read. Use this when each field has a fixed qualifier.
The first few characters in each column are ignored while reading the
file. Default is 1.

**Text file preview -** Displays the files with a vertical line between
the fields. The fields are decided based on the selected delimiters.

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
