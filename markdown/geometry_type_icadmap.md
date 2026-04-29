#### GEOMETRY TYPE {#t132469 .heading4}

By default, all the feature classes are served as Compound. Also, a
secondary geometry field of type Text is served for each feature class.

This keyword allows you to specify the geometry type(s) for a feature
class.

**Syntax:**

\[GEOMETRY TYPE\]

LEVEL\<Level Number\>=\<comma separated geometry type(s)\>

DEFAULT=\<comma separated geometry type(s)\>

Valid values for Geometry types are LINE, POINT, AREA, COMPOUND and
TEXT.

If more than one geometry type is specified for a level number (feature
class), additional geometry fields will be added for every geometry
type. The first specified geometry field will be the primary geometry
field. The geometry type specified by the DEFAULT keyword will be used
for all the levels that do not have the geometry type specified for
them. If the data server encounters an element whose geometry does not
conform to any of the geometry fields specified, that particular record
is skipped.

**Example:**

\[GEOMETRY TYPE\]

LEVEL36=COMPOUND, TEXT

DEFAULT=POINT

In this case, Level 36 is served with gdbAnySpatial as the primary
geometry and gdbGraphicText as the secondary geometry. All the other
feature classes are served with gdbPoint as the primary geometry. So,
for example, if the data server encounters a polygon geometry while
serving the text geometry field for Level 36, a NULL value is served for
the text geometry field.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [I/CAD MAP Data Server .INI                                           |
| File](the_i_cad_map_data_server_.ini_file.htm){target="_self"}        |
|                                                                       |
| [NUMBER OF LINKAGES](number_of_linkages.htm){target="_self"}          |
|                                                                       |
| [RICH TEXT, SERVE RICH                                                |
| TEXT](rich_text,_serve_rich_text.htm){target="_self"}                 |
+-----------------------------------------------------------------------+
