### Introduction {#t121584 .heading3}

The **Define Text File Server Format File** utility reads various text
files to bring the data into GeoMedia. The format of the input file must
be defined before connecting to the dataset.

The utility consists of two primary parts.

- Application window titled **Define Text File Server Format**. The
  application window is a resizable, empty client area with **File**,
  **Edit**, and **Help** menus. If you already have an active .tfd file
  defined, you can select **Edit \> Text Format Definition** on the
  **Define Text File Server Format** dialog.
- Wizard started from the **Text Format Definition** menu item. Use the
  wizard dialogs or panels to define the format of the input data file
  by displaying the file in the preview window.

Input

The data file to be displayed in GeoMedia through the Text File data
server is the input to the utility. The input file can be any text file,
and may just be a sample of the type of file to be served.

Output

The output is the .tfd file that contains the format definition of the
input file. The output file is a simple text file. The utility writes
the format of the input text file in such a way that the GDO server can
understand.

Terminology

The terminology used in the wizard to define the format definition file
is as follows:

**Row** -- Each line in the input data file is called a row.

**Delimited data** -- Data is delimited by spaces or characters such as
commas or/and semicolons. The delimiters must be different from the data
representation.

**Fixed-width data** -- Input data file has a fixed format with the
columns aligned in the file.

**Uniform row** -- Every row in the input data file has the same data
format.

**Non-uniform row** -- Each row in the input data file can contain
different types of data. For instance, each row with the coordinate
information might be followed by a row of comment. Generally, in such
cases, the row with the coordinate information contains a line
identifier. This information is used in defining the format.

**Single coordinates per row** -- Each row in the file has a single
coordinate value (X, Y, Z).

**Multiple coordinates per row** -- Each row in the file has multiple
coordinate values. For instance, all the coordinates of a particular
record of a line feature class might be defined in a single row.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Text File Server Format File                  |
| Utility](121582.htm){target="_self"}                                  |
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
