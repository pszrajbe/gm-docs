#### SERVE BLOCK TEXT {#t132367 .heading4}

If the value is set to TRUE, the data server serves the block's text
components as a GeometryCollection in a field of type/subtype
gdbGraphic/gdbGraphicsText.  If the value is set to FALSE, the block's
text components are not served. The default value is FALSE.  If this
option is TRUE, but a particular block does not contain text, then a
NULL geometry is served for that block.

If the value is set to EXPLODE, the data server processes the block's
text components as separate entities. Thus, the data server will
generate different records for a block entity, with the graphic
properties of the respective text components. The feature class criteria
are applied on each of the text components individually.

For example, suppose that a particular block has three text components
with the text strings "text1", "text2", "text3". When this INI variable
is set to TRUE, the data server will serve this as a collection of text
geometries with the graphic properties of the block. When the INI
variable is set to FALSE, the data server will not serve the geometry --
a NULL geometry is served with the graphic properties of the block. When
this INI variable is set to EXPLODE, the data server will serve three
different records for each of the text components with the graphic
properties of the respective text components.

In the *.csd* file, the fields must be defined with the appropriate
geometry types/subtypes, for receiving the various block data.  If you
request the text without providing a GraphicsText field, then the INI
file variables will be ignored.

The default value is FALSE.

**Syntax:**

SERVE BLOCK TEXT: \<TRUE\|FALSE\|EXPLODE\>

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
