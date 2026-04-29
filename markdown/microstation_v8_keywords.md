#### MicroStation V8 Keywords {#t132369 .heading4}

The following .*ini* keywords apply only to the MicroStation V8 scanner:
**GRAPHICSTEXTSTRING DELIMITER:**, **SERVE CELL ORIGIN**, **SERVE CELL
GEOMETRY**, **SERVE CELL TEXT**, and **SERVE TEXTNODE AS MULTILINE
TEXT**.

If a cell is to be expanded and it includes both geometry and text, then
both of the latter two options should be set.  However, cells that
include just geometry, or just text, need not have the other geometry
field present, unused, and populated with nulls.

In your *.csd* file, you must have defined the appropriate geometry
types for receiving the various cell data.  If you request the origin
without providing a Point field, the geometry without providing an
AnySpatial field, or the text without providing a GraphicsText field,
then the *.ini* file variables are ignored.

Orphan cells will be served as boundary polygons irrespective of these
keywords.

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
