#### FORCE TEXT JUSTIFICATION (CAD) {#t132355 .heading4}

There are cases in which the exact position of IGDS text cannot be
accurately determined due to idiosyncrasies of its storage in design
files and MicroStation font resource files. This is most common in
instances in which there is center or right/top justified text.

The **FORCE TEXT JUSTIFICATION:** .*ini* keyword serves all IGDS text
left-justified. It sets the alignment of each output TextPointGeometry
to the designated setting, minimizing or limiting text positioning
errors. By default, in absence of this .*ini* keyword, each IGDS text
element is served with its actual justification.

While use of this .*ini* keyword does not preserve the original
justification of the IGDS text, it does correctly position the text,
assuming selection of a TrueType font for display that maps well to the
font used in MicroStation.

**Syntax:**

FORCE TEXT JUSTIFICATION: LOWERLEFT/CENTERLEFT/UPPERLEFT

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
