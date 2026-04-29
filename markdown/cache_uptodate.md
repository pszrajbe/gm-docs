#### CACHE UPTODATE {#t132351 .heading4}

This keyword specifies whether the cache file is to be treated by the
software as if it was always current, If set to TRUE, the software will
not do date comparisons between the data in the cache file and the
original design files. However, the software will continue to perform
incremental cache updates for missing files is necessary. Setting this
keyword to TRUE can improve performance for those situations where the
original data is static and not subject to change. The default value is
FALSE, which means that the software will always do date comparisons and
update the cache to reflect changes in the original design files.

**Syntax:**

CACHE UPTODATE: \<TRUE\|FALSE\|T\|F\>

**Example:**

CACHE UPTODATE: TRUE

+--------------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                   |
|                                                                                            |
| [CAD Data Server .INI File](the_cad_data_server_ini_file.htm){target="_self"}              |
|                                                                                            |
| [General Keywords](general_keywords.htm){target="_self"}                                   |
|                                                                                            |
| [CACHE FILE](cache_file.htm){target="_self"}                                               |
|                                                                                            |
| [LOCK TIMEOUT THRESHOLD](lock_timeout_threshold.htm){target="_self"}                       |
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
