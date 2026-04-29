#### SERVE NUMERIC WIDTH AS INTEGER:, SERVE NUMERIC WIDTH AS LONG:, and SERVE NUMERIC WIDTH AS SINGLE {#t132346 .heading4}

The **SERVE NUMERIC WIDTH AS INTEGER:**, **SERVE NUMERIC WIDTH AS
LONG:**, and **SERVE NUMERIC WIDTH AS SINGLE** keywords let you override
the default Native-GDO Type field mapping.  As according to default
mapping, the Numeric dBASE type having field width less than 10 with
zero (0) decimal places will be served as gdbLong.  Otherwise, it will
be served as gdbDouble. To force serving of a numeric field up to a
certain width as gdbInteger, gdbLong, or gdbSingle, the INI variables
**SERVE NUMERIC WIDTH AS INTEGER**, **SERVE NUMERIC WIDTH AS LONG**, and
**SERVE NUMERIC WIDTH AS SINGLE** are supported. According to default
mapping, the Float dBASE type will be served as gdbDouble.  The **SERVE
NUMERIC WIDTH AS SINGLE:** keyword is also applicable to force serving
of the float field with zero or more decimal places up to a certain
width as gdbSingle.  Presence of these INI variables will override the
default Native-GDO Type field mapping. The default value for the **SERVE
NUMERIC WIDTH AS LONG** keyword is 10.

**Syntax:**

SERVE NUMERIC WIDTH AS INTEGER:\<Number of characters width\>

SERVE NUMERIC WIDTH AS LONG:\<Number of characters width\>

SERVE NUMERIC WIDTH AS SINGLE:\<Number of characters width\>

**Example:**

SERVE NUMERIC WIDTH AS INTEGER:6

SERVE NUMERIC WIDTH AS LONG:11

SERVE NUMERIC WIDTH AS SINGLE:20

+------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                               |
|                                                                        |
| [ArcView Data Server .INI                                              |
| File](the_arcview_data_server_ini_file.htm){target="_self"}            |
|                                                                        |
| [COORDINATE SYSTEM (ArcView)](coordinate_system.htm){target="_self"}   |
|                                                                        |
| [MEASURE COLUMN ALIAS:, MINIMUM MEASURE COLUMN ALIAS:, AND MAXIMUM     |
| MEASURE COLUMN                                                         |
| ALIAS](measure_column_alias_minimum_maximum_alias.htm){target="_self"} |
|                                                                        |
| [TEXT ENCODING](text_encoding.htm){target="_self"}                     |
+------------------------------------------------------------------------+
