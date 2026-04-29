#### MEASURE COLUMN ALIAS:, MINIMUM MEASURE COLUMN ALIAS:, AND MAXIMUM MEASURE COLUMN ALIAS {#t132344 .heading4}

**MEASURE COLUMN ALIAS:**, **MINIMUM MEASURE COLUMN ALIAS:**, and
**MAXIMUM MEASURE COLUMN ALIAS:**  keywords let you override the default
names of measure GFields created by the server for measured and 3-D
shape types. The default values of **MEASURE COLUMN ALIAS:** keyword is
**Measure**, **MINIMUM MEASURE COLUMN ALIAS:** keyword is
**MeasureMin**, and **MAXIMUM MEASURE COLUMN ALIAS:** keyword is
**MeasureMax**. The ArcView data server first looks for entries in the
INI file and, if found, the alias is used.  Otherwise, the default names
are used.  ArcView server validates the field names specified through
INI keys for GDO standards before exposing them.

**Syntax:**

MEASURE COLUMN ALIAS:\<Alias name for measure field\>

MINIMUM MEASURE COLUMN ALIAS:\<Alias name for MeasureMin field\>

MAXIMUM MEASURE COLUMN ALIAS:\<Alias name for MeasureMax field\>

**Example:**

MEASURE COLUMN ALIAS:Distance

MINIMUM MEASURE COLUMN ALIAS:FromMeasure

MAXIMUM MEASURE COLUMN ALIAS:ToMeasure.

+-----------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                |
|                                                                                         |
| [ArcView Data Server .INI File](the_arcview_data_server_ini_file.htm){target="_self"}   |
|                                                                                         |
| [COORDINATE SYSTEM (ArcView)](coordinate_system.htm){target="_self"}                    |
|                                                                                         |
| [SERVE NUMERIC WIDTH AS INTEGER:, SERVE NUMERIC WIDTH AS LONG:, and SERVE NUMERIC WIDTH |
| AS                                                                                      |
| SINGLE](serve_numeric_width_as_integer_serve_numeric_width_as_long.htm){target="_self"} |
|                                                                                         |
| [TEXT ENCODING](text_encoding.htm){target="_self"}                                      |
+-----------------------------------------------------------------------------------------+
