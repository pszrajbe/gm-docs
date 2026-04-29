#### TEXT {#t132386 .heading4}

The **TEXT:** keyword is required in the case where a MapInfo coverage
contains text geometry in addition to other graphic data (for example,
point, line, and/or area graphics ). In this case, if you want to view
the text geometry, you must use the **TEXT:** keyword to enable text
geometry for each coverage. If you do not use the **TEXT:** keyword to
enable text geometry, only graphic data is served up ( point, line,
and/or area geometry), and the text geometry is not served up. If a
coverage contains only text, you can use the **GEOMETRY TYPE:** keyword
to specify that text is the geometry type for that coverage. If you
specify **GRAPHICSTEXT** as the **GEOMETRY TYPE**, you do not need to
use the **TEXT:** keyword to display the text geometry.

**Syntax:**

TEXT:

\<MapInfoTable1\>=ENABLED

\<MapInfoTable2\>=ENABLED

**Example:**

TEXT:

roads=ENABLED

rivers=ENABLED

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If the data contains text
features, there must be an entry in the .*ini* fi*le (*either **TEXT:**
or **GEOMETRY TYPE:**) for the MapInfo data server to serve up the text
features. If there is no entry in the .*ini* file, text features will
not be served up.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [MapInfo Data Server .INI                                             |
| File](the_mapinfo_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [COORDINATE SYSTEM                                                    |
| (MapInfo)](coordinate_systemmi.htm){target="_self"}                   |
|                                                                       |
| [GEOMETRY TYPE (MapInfo)](geometry_type.htm){target="_self"}          |
+-----------------------------------------------------------------------+
