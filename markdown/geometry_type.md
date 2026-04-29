#### GEOMETRY TYPE (MapInfo) {#t132385 .heading4}

MapInfo data can have point, linear, areal and text data all in one map.
The default behavior of the data server is to serve up all the geometry
as the compound data type (gdbAnySpatial). The MapInfo data server
allows you to use the optional **GEOMETRY TYPE:** keyword to change this
default behavior and to serve up geometry from a particular coverage as
a specific geometry type.\
 \
If you have enough familiarity with your data to be able to determine
what is the geometry type of a feature class, you can use the **GEOMETRY
TYPE:** keyword to specify that a feature class is either an areal,
linear, point, or text feature. With the exception of text, if an entry
in the *.ini* file does not exist for a particular feature class, it is
treated as the gdbAnySpatial geometry type, and all the geometry for the
feature is served up as this type. If an entry does exist indicating the
geometry type, the data is served up as the indicated type, dropping out
any data that does not match the type you specified.  If the data
contains text features, there must be an entry in the *.ini* file
(either GEOMETRY TYPE: or TEXT:) for the MapInfo data server to serve up
the text features.  If there is no entry in the *.ini* file, text
features will not be served up.\
 \
The geometry type can be one of the following types:

- POINT
- LINE
- AREA
- COMPOUND
- TEXT

For backward compatibility, the data server will also support the old
GEOMETRY TYPE keyword values -- POINT, LINEAR, AREAL, ANYSPATIAL and
TEXT.

**Syntax:**

GEOMETRY TYPE:

\<MapInfoTable1\>=\<geometry type\>

\<MapInfoTable2\>=\<geometry type\>

**Example:**

GEOMETRY TYPE:

roads=LINE

airports=POINT

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [MapInfo Data Server .INI                                             |
| File](the_mapinfo_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [COORDINATE SYSTEM                                                    |
| (MapInfo)](coordinate_systemmi.htm){target="_self"}                   |
|                                                                       |
| [TEXT](text.htm){target="_self"}                                      |
+-----------------------------------------------------------------------+
