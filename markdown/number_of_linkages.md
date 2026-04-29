#### NUMBER OF LINKAGES {#t132470 .heading4}

By default, the EntityNumber1 and OccurrenceNumber1 fields are added for
every feature class. This way, only the first linkage value for the
element can be served by the data server.

This keyword allows you to specify the number of linkages to serve for
every feature class. The names of these fields are of the form
EntityNumber\<numeric value\>, OccurrenceNumber\< numeric value\>, and
these are constructed by appending a numeric value to "EntityNumber" and
"OccurrenceNumber". The number of linkages specified by the **DEFAULT**
keyword will be used for all the levels that do not have the number of
linkages specified for them.

**Syntax:**

\[NUMBER OF LINKAGES\]

LEVEL\<Level Number\>=\<number of linkages\>

DEFAULT=\<number of linkages\>

**Example:**

\[NUMBER OF LINKAGES\]

LEVEL10=3

DEFAULT=2

In this case, Level 10 will be served with three sets of linkage fields,
while all the other feature classes are served with two sets of linkages
fields.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [I/CAD MAP Data Server .INI                                           |
| File](the_i_cad_map_data_server_.ini_file.htm){target="_self"}        |
|                                                                       |
| [GEOMETRY TYPE](geometry_type_icadmap.htm){target="_self"}            |
|                                                                       |
| [RICH TEXT, SERVE RICH                                                |
| TEXT](rich_text,_serve_rich_text.htm){target="_self"}                 |
+-----------------------------------------------------------------------+
