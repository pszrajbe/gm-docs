### CAD Data Server .INI File {#t132348 .heading3}

The CAD data server allows you to use a *.ini* file to control the
manner in which it processes your CAD data. Unlike the other data
servers, the CAD data server refers to the *.ini* file as the *scanner
.ini file.* You specify the name and location of the scanner *.ini* file
using the **Define CAD Server Schema File** utility.

See the Define CAD Server Schema File Help for additional information
about the scanner *.ini* file.

The scanner .*ini* file allows you to specify that the CAD server is to
use persistent caching, which can improve system performance. Persistent
caching can increase the speed of feature display, by eliminating the
multiple scanning of map files. This is achieved by storing the scanned
information in a cache file. The CAD server caches geometry locations in
a temporary Access database file. By default, this database file is
deleted when you close the CAD connection. However, you can use a
scanner *.ini* file to specify that the CAD server is to keep this
geometry cache file for subsequent use. If you want to conserve disk
space, multiple users of the same data set can share the same cache
file. If you do not specify a scanner .*ini* file, the software uses the
normal temporary cache file.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Data Server .INI Files](132334.htm){target="_self"}                  |
|                                                                       |
| [Creating Data Server .INI                                            |
| Files](creating_data_server_ini_files.htm){target="_self"}            |
|                                                                       |
| [ArcView Data Server .INI                                             |
| File](the_arcview_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [File Geodatabase Data Server .INI File -                             |
| Introduction](532019.htm){target="_self"}                             |
|                                                                       |
| [I/CAD MAP Data Server .INI                                           |
| File](the_i_cad_map_data_server_.ini_file.htm){target="_self"}        |
|                                                                       |
| [KML Data Server .INI File](137675.htm){target="_self"}               |
|                                                                       |
| [MapInfo Data Server .INI                                             |
| File](the_mapinfo_data_server_ini_file.htm){target="_self"}           |
|                                                                       |
| [WCS Data Server .INI File](264770.htm){target="_self"}               |
|                                                                       |
| [WMS Data Server .INI File](608630.htm){target="_self"}               |
|                                                                       |
| [WMTS Data Server .INI File](710634.htm){target="_self"}              |
+-----------------------------------------------------------------------+
