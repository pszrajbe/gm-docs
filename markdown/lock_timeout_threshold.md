#### LOCK TIMEOUT THRESHOLD {#t132352 .heading4}

This keyword specifies a timeout value for locks. The CAD data server
uses a lock column to control multiple access to the cache file. The
lock is set before the software performs date comparisons and updates,
and then released when this process is completed. You can use the **LOCK
TIMEOUT THRESHOLD:** keyword to handle the case where there is an
abnormal termination of processing that results in locks being left
uncleared. If the timeout value is exceeded, the software will issue an
error message and you will be able to either discard the current cache
file, or manually clear the locks that have been set in the *mapinfo*
table. You should set the **LOCK TIMEOUT THRESHOLD:** to a reasonable
value that is based on the size of the design files. The value should be
long enough to allow for normal scanning and updates to the cache file,
but short enough to notify you within a reasonable amount of time that a
locking error has occurred. The default value is 60 seconds.

**Syntax:**

LOCK TIMEOUT THRESHOLD: \<timeout value in seconds\>

**Example:**

LOCK TIMEOUT THRESHOLD: 90

+--------------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                   |
|                                                                                            |
| [CAD Data Server .INI File](the_cad_data_server_ini_file.htm){target="_self"}              |
|                                                                                            |
| [General Keywords](general_keywords.htm){target="_self"}                                   |
|                                                                                            |
| [CACHE FILE](cache_file.htm){target="_self"}                                               |
|                                                                                            |
| [CACHE UPTODATE](cache_uptodate.htm){target="_self"}                                       |
|                                                                                            |
| [IGDS Keywords](igds_keywords.htm){target="_self"}                                         |
|                                                                                            |
| [GRAPHICSTEXTSTRING DELIMITER](graphicstextstring_delimiter.htm){target="_self"}           |
|                                                                                            |
| [FORCE TEXT JUSTIFICATION (CAD)](force_text_justification.htm){target="_self"}             |
|                                                                                            |
| [SERVE CELL ORIGIN, SERVER CELL GEOMETRY, and SERVE CELL TEXT                              |
| Keywords](serve_cell_keywords.htm){target="_self"}                                         |
|                                                                                            |
| [SERVE CELL ORIGIN](serve_cell_origin.htm){target="_self"}                                 |
|                                                                                            |
| [SERVE CELL GEOMETRY](serve_cell_geometry.htm){target="_self"}                             |
|                                                                                            |
| [SERVE CELL TEXT](serve_cell_text.htm){target="_self"}                                     |
|                                                                                            |
| [TEXT ORIGIN BY RANGE](text_origin_by_range.htm){target="_self"}                           |
|                                                                                            |
| [SERVE RICH TEXT: TRUE/FALSE (And the Related INI                                          |
| Keywords)](serve_rich_text__true_false_(and_the_related_ini_keywords).htm){target="_self"} |
|                                                                                            |
| [GROUP TEXT BY GRAPHIC GROUP:                                                              |
| TRUE/FALSE](group_text_by_graphic_group___true_false.htm){target="_self"}                  |
|                                                                                            |
| [GROUP GEOMETRY BY GRAPHIC GROUP:                                                          |
| TRUE/FALSE:](group_geometry_by_graphic_group___true_false_.htm){target="_self"}            |
|                                                                                            |
| [AutoCAD Keywords](autocad_keywords.htm){target="_self"}                                   |
|                                                                                            |
| [SERVE BLOCK ORIGIN](serve_block_origin.htm){target="_self"}                               |
|                                                                                            |
| [SERVE BLOCK GEOMETRY](serve_block_geometry.htm){target="_self"}                           |
|                                                                                            |
| [SERVE BLOCK TEXT](serve_block_text.htm){target="_self"}                                   |
|                                                                                            |
| [SERVE RICH TEXT: TRUE/FALSE:](serve_rich_text___true_false_.htm){target="_self"}          |
|                                                                                            |
| [MicroStation V8 Keywords](microstation_v8_keywords.htm){target="_self"}                   |
|                                                                                            |
| [GRAPHICSTEXTSTRING DELIMITER: (MicroStation                                               |
| V8)](graphicstextstring_delimiter__(microstation_v8).htm){target="_self"}                  |
|                                                                                            |
| [SERVE RICH TEXT: TRUE/FALSE (MicroStation V8):](287322.htm){target="_self"}               |
|                                                                                            |
| [GROUP TEXT BY GRAPHIC GROUP:                                                              |
| TRUE/FALSE](group_text_by_graphic_group___true_false_1.htm){target="_self"}                |
|                                                                                            |
| [GROUP GEOMETRY BY GRAPHIC GROUP:                                                          |
| TRUE/FALSE:](group_geometry_by_graphic_group___true_false__1.htm){target="_self"}          |
|                                                                                            |
| [FORCE TEXT JUSTIFICATION : LOWERLEFT / CENTERLEFT /                                       |
| UPPERLEFT:](264896.htm){target="_self"}                                                    |
|                                                                                            |
| [SERVE TEXTNODE AS MULTILINE TEXT](264898.htm){target="_self"}                             |
|                                                                                            |
| [MAXIMUM NUMBER OF FILES OPEN](265569.htm){target="_self"}                                 |
+--------------------------------------------------------------------------------------------+
