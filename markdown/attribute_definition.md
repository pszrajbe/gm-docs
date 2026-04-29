### Attribute Definition {#t121607 .heading3}

Use the **Attribute Definition** dialog to define the attribute columns.
The DefTFD utility can handle any number of attribute columns. If you
did not select a sample data file in the first panel and if you chose
the data type **Delimited**, the number of fields is fixed to 20 in this
panel.

![](o121608.png){#f121608 .hgdalloutputslinkedgeomediatemplate
height="425" width="672" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Options {#dialog-options .heading3}

**Attribute name** - Specify the attribute name to be used for the
column. Select the attribute name from the following keywords, or type
it in as a unique name:

- NOC -- Specifies that the column is the "Number of coordinates" value.
  This column is not served as an attribute by the GDO server.
- Skip -- Specifies that the column be skipped from being served by the
  GDO server.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} GeoMedia does not allow field
names to have spaces or any special characters (other than the
underscore character).  At least one attribute must be defined for
identifying a spatial feature.

**Attribute Data Type** - Specify the type for each attribute. The
attribute data type must be selected from the available list. The
supported data types are:

- Text
- Memo
- Byte
- Integer
- Long Integer
- Single
- Double
- Currency
- Boolean
- Date
- GUID

**Size** - Set the size of the attribute for text attributes. Enabled
when the attribute data type is **Text**. For all other cases, this is
disabled. Default is 20.

**Set attribute definition** - To set the data type and the attribute
name, place a data point on a column, and then specify the attribute
data type and the attribute name. To validate and register the data,
click the **Set attribute definition** button before proceeding to the
next attribute field. Duplicate name entries are not allowed. The
attribute name is reflected in the respective column of preview only
after clicking this button.

The attributes of only the first record are displayed in the preview
window (if the attributes are present on different row(s) than the
coordinates); the column breaks set for this row might not apply to the
other rows in case of fixed-width data. Hence this attribute information
has to be delimited; it cannot be fixed-width except in the case of
point geometry. When the column format is of type "Combination",
delimiters set previously in the "Delimited Definition" are used in this
panel also.

**Finish** - Close the Wizard dialog; but the .tfd file remains active
and its name is shown in the title bar. You have the option of saving or
closing the file using the **File** menu.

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
| [Geometry Definition -                                                |
| Point](geometry_definition_point.htm){target="_self"}                 |
|                                                                       |
| [Geometry Definition - Line and                                       |
| Area](geometry_definition_-_line_and_area.htm){target="_self"}        |
|                                                                       |
| [About Hexagon](573725_8.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_7.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
