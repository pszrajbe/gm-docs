#### TEXT ENCODING {#t132345 .heading4}

The **TEXT ENCODING:** keyword allows you to specify the text encoding
of the source data.

The value of  \<text encoding\> must be set to any one of the following:

- ANSI
- UTF-8
- UTF-16
- UTF-16BE

The default value is ANSI, in the absence of an INI key/INI file or
invalid value.

**Syntax:**

TEXT ENCODING:

\<theme1\> = \<text encoding\>

\<theme2\> = \<text encoding\>

The option in the INI file for "all themes" is as follows:

TEXT ENCODING:

\<AV Workspace name\>=\<text encoding\>

**Example:**

TEXT ENCODING:

Cities=ANSI

States=UTF-8

Rivers=UTF-16

Interstates=UTF-16BE

When the same encoding is applicable to all themes under the
*/USSampleData* folder:

TEXT ENCODING:

USSampleData=UTF-8

+-----------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                |
|                                                                                         |
| [ArcView Data Server .INI File](the_arcview_data_server_ini_file.htm){target="_self"}   |
|                                                                                         |
| [COORDINATE SYSTEM (ArcView)](coordinate_system.htm){target="_self"}                    |
|                                                                                         |
| [MEASURE COLUMN ALIAS:, MINIMUM MEASURE COLUMN ALIAS:, AND MAXIMUM MEASURE COLUMN       |
| ALIAS](measure_column_alias_minimum_maximum_alias.htm){target="_self"}                  |
|                                                                                         |
| [SERVE NUMERIC WIDTH AS INTEGER:, SERVE NUMERIC WIDTH AS LONG:, and SERVE NUMERIC WIDTH |
| AS                                                                                      |
| SINGLE](serve_numeric_width_as_integer_serve_numeric_width_as_long.htm){target="_self"} |
+-----------------------------------------------------------------------------------------+
