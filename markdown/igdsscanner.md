#### IGDS Scanner {#t121450 .heading4}

The CAD Data Server provides an interface for serving data from CAD
warehouses. The IGDS graphic scanner reads the design files for the CAD
server. This section documents the IGDS scanner.

### Native Data Model {#native-data-model .heading3}

#### Geometry Storage {#geometry-storage .heading4}

The geometry is stored in the design files as per the IGDS format. None
of the Bentley-MicroStation extensions of IGDS format are supported
except shared cell.

##### Z values in 2D design files {#z-values-in-2d-design-files .heading5}

In 2D files the Z range will be set in IGDS/MicroStation, by default, to
maximum negative 32 bit integer value. If the contour value is not set,
these applications put -2 billion value as the low Z range and not zero.
This is because zero is also considered as a valid elevation point.

### Versions and Variations {#versions-and-variations .heading3}

IGDS Scanner supports the geometry types as mentioned in the
Native-to-GDO Geometry Type Mapping table. MicroStation-K and higher
version design files are not supported.

### Native-to-GDO Field Type Mapping {#native-to-gdo-field-type-mapping .heading3}

The following table identifies the native field types.

+-----------------------+-----------------------+-----------------------+
| Native Field Name as  | Native Field Meaning  | Can this graphic      |
| exposed in the .csd   |                       | attribute be used to  |
| file                  |                       | set criteria?         |
+-----------------------+-----------------------+-----------------------+
| CellName              | The name of the       | Yes                   |
|                       | MicroStation Cell     |                       |
|                       | element.              |                       |
+-----------------------+-----------------------+-----------------------+
| CellScaleX            | Specifies the scale   | Yes                   |
|                       | factor along the      |                       |
|                       | x-axis. This is       |                       |
|                       | applicable only to    |                       |
|                       | elements of Type 2    |                       |
|                       | (cell) and Type 35    |                       |
|                       | (shared cell          |                       |
|                       | instance).            |                       |
+-----------------------+-----------------------+-----------------------+
| CellScaleY            | Specifies the scale   | Yes                   |
|                       | factor along the      |                       |
|                       | y-axis. This is       |                       |
|                       | applicable only to    |                       |
|                       | elements of Type 2    |                       |
|                       | (cell) and Type 35    |                       |
|                       | (shared cell          |                       |
|                       | instance).            |                       |
+-----------------------+-----------------------+-----------------------+
| CellScaleZ            | Specifies the scale   | Yes                   |
|                       | factor along the      |                       |
|                       | z-axis. This is       |                       |
|                       | applicable only to    |                       |
|                       | elements of Type 2    |                       |
|                       | (cell) and Type 35    |                       |
|                       | (shared cell          |                       |
|                       | instance).            |                       |
+-----------------------+-----------------------+-----------------------+
| ElementColor          | The color of an       | Yes                   |
|                       | element. This is      |                       |
|                       | stored as a value in  |                       |
|                       | the 0-255 range.      |                       |
+-----------------------+-----------------------+-----------------------+
| ElementLevel          | The level (from 0-    | Yes                   |
|                       | 63), on which an      |                       |
|                       | element is placed.    |                       |
|                       | Data in the design    |                       |
|                       | file is segregated    |                       |
|                       | into 63 drawing       |                       |
|                       | levels. Levels are    |                       |
|                       | similar to            |                       |
|                       | transparent overlays  |                       |
|                       | that can be put       |                       |
|                       | together to form a    |                       |
|                       | complete drawing.     |                       |
+-----------------------+-----------------------+-----------------------+
| ElementStyle          | Part of the symbology | Yes                   |
|                       | of an element. For    |                       |
|                       | example, whether a    |                       |
|                       | line is solid,        |                       |
|                       | continuous dashes,    |                       |
|                       | dots and dashes, and  |                       |
|                       | so on. This is an     |                       |
|                       | index in the range 0  |                       |
|                       | to 7.                 |                       |
|                       |                       |                       |
|                       | The values 0 to 7     |                       |
|                       | represent the         |                       |
|                       | following line        |                       |
|                       | styles.               |                       |
|                       |                       |                       |
|                       | 0 - Solid             |                       |
|                       |                       |                       |
|                       | 1 - Dotted            |                       |
|                       |                       |                       |
|                       | 2 - Medium Dash       |                       |
|                       |                       |                       |
|                       | 3 - Long Dash         |                       |
|                       |                       |                       |
|                       | 4 - Dot Dash          |                       |
|                       |                       |                       |
|                       | 5 - Short Dash        |                       |
|                       |                       |                       |
|                       | 6 - Dash Double Dot   |                       |
|                       |                       |                       |
|                       | 7 - Long Dash Short   |                       |
|                       | Dash                  |                       |
|                       |                       |                       |
|                       |                       |                       |
+-----------------------+-----------------------+-----------------------+
| ElementType           | This specifies the    | Yes                   |
|                       | type of the           |                       |
|                       | MicroStation element. |                       |
+-----------------------+-----------------------+-----------------------+
| ElementWeight         | The line weight of an | Yes                   |
|                       | element in pixels,    |                       |
|                       | stored as a value in  |                       |
|                       | the 0-31 range, where |                       |
|                       | 0 is lightest         |                       |
|                       | (narrowest) and 31 is |                       |
|                       | heaviest.             |                       |
+-----------------------+-----------------------+-----------------------+
| ElementZ              | Specifies the Z       | No                    |
|                       | coordinate value      |                       |
|                       | associated with the   |                       |
|                       | IGDS element in       |                       |
|                       | either a 2D or 3D     |                       |
|                       | design file.          |                       |
+-----------------------+-----------------------+-----------------------+
| EntityNumber          | This corresponds to   | Yes                   |
|                       | the entitynum column  |                       |
|                       | in the MSCATALOG row  |                       |
|                       | for a particular      |                       |
|                       | table. This contains  |                       |
|                       | the entity number of  |                       |
|                       | the table. The entity |                       |
|                       | number is a positive  |                       |
|                       | integer from 1 to     |                       |
|                       | 65535 that uniquely   |                       |
|                       | identifies the table  |                       |
|                       | to the database. Each |                       |
|                       | table used with a     |                       |
|                       | design file must have |                       |
|                       | a unique entity       |                       |
|                       | number.               |                       |
+-----------------------+-----------------------+-----------------------+
| FontNumber            | Specifies the font    | Yes                   |
|                       | number of the IGDS    |                       |
|                       | text element.         |                       |
+-----------------------+-----------------------+-----------------------+
| FullName              | Specifies the name of | No                    |
|                       | the map file along    |                       |
|                       | with its path. This   |                       |
|                       | is not an element of  |                       |
|                       | the MicroStation      |                       |
|                       | element.              |                       |
+-----------------------+-----------------------+-----------------------+
| GraphicGroupNumber    | Specifies the number  | Yes                   |
|                       | associated with a     |                       |
|                       | graphic group.        |                       |
+-----------------------+-----------------------+-----------------------+
| GraphicTextString     | This field is not the | No                    |
|                       | attribute of a        |                       |
|                       | MicroStation element  |                       |
|                       | header. This field is |                       |
|                       | used to populated the |                       |
|                       | text valued           |                       |
|                       | associated with a     |                       |
|                       | text element as       |                       |
|                       | gdbText.              |                       |
+-----------------------+-----------------------+-----------------------+
| GraphicTextStringMemo | This field is not the | No                    |
|                       | attribute of a        |                       |
|                       | MicroStation element  |                       |
|                       | header. This field is |                       |
|                       | used to populated the |                       |
|                       | text valued           |                       |
|                       | associated with a     |                       |
|                       | text element as       |                       |
|                       | gdbMemo.              |                       |
+-----------------------+-----------------------+-----------------------+
| ID                    | This is not an        | No                    |
|                       | attribute of the      |                       |
|                       | MicroStation element. |                       |
|                       | This is used to serve |                       |
|                       | as the primary key    |                       |
|                       | for the CAD data      |                       |
|                       | server.               |                       |
+-----------------------+-----------------------+-----------------------+
| MapName               | Specifies the name of | No                    |
|                       | the map file in which |                       |
|                       | the element is        |                       |
|                       | present. This is not  |                       |
|                       | an attribute of the   |                       |
|                       | MicroStation element. |                       |
+-----------------------+-----------------------+-----------------------+
| OccurrenceNumber      | Specifies the row of  | Yes                   |
|                       | the database table    |                       |
|                       | that is linked to the |                       |
|                       | element.              |                       |
+-----------------------+-----------------------+-----------------------+
| PathName              | Specifies the path of | No                    |
|                       | the map file in which |                       |
|                       | the element is        |                       |
|                       | present. This is not  |                       |
|                       | an attribute of the   |                       |
|                       | MicroStation element. |                       |
+-----------------------+-----------------------+-----------------------+
| TextHeight            | Specifies the height  | Yes                   |
|                       | of the text           |                       |
|                       | characters in an IGDS |                       |
|                       | text element in       |                       |
|                       | decimal master design |                       |
|                       | file units of the     |                       |
|                       | corresponding design  |                       |
|                       | file.                 |                       |
+-----------------------+-----------------------+-----------------------+
| TextWidth             | Specifies the width   | Yes                   |
|                       | of the text           |                       |
|                       | characters in an IGDS |                       |
|                       | text element in       |                       |
|                       | decimal master design |                       |
|                       | file units of the     |                       |
|                       | corresponding design  |                       |
|                       | file.                 |                       |
+-----------------------+-----------------------+-----------------------+
| ElementColorRGB       | This field is used to | No                    |
|                       | populate the element  |                       |
|                       | color as RGB value.   |                       |
|                       | This field is used    |                       |
|                       | for the LE extension. |                       |
+-----------------------+-----------------------+-----------------------+
| ElementFillColorRGB   | This field is used to | No                    |
|                       | populate the element  |                       |
|                       | fill color as RGB     |                       |
|                       | value. This field is  |                       |
|                       | used for the LE       |                       |
|                       | extension.            |                       |
+-----------------------+-----------------------+-----------------------+
| FontName              | This field is used to | No                    |
|                       | populate the font     |                       |
|                       | name used while       |                       |
|                       | serving text          |                       |
|                       | geometry. The font    |                       |
|                       | name is retrieved by  |                       |
|                       | reading the INI       |                       |
|                       | parameters. This      |                       |
|                       | field is used for the |                       |
|                       | LE extension.         |                       |
+-----------------------+-----------------------+-----------------------+
| FontSizeHiMetric      | This field is used to | No                    |
|                       | populate the font     |                       |
|                       | size of the text      |                       |
|                       | element in HiMetric   |                       |
|                       | units. This value is  |                       |
|                       | calculated by         |                       |
|                       | multiplying the text  |                       |
|                       | height with a value   |                       |
|                       | of                    |                       |
|                       | (35.27777777777775)   |                       |
|                       | and the font scaling  |                       |
|                       | factor as mentioned   |                       |
|                       | in the INI file. This |                       |
|                       | field is used for the |                       |
|                       | LE extension.         |                       |
+-----------------------+-----------------------+-----------------------+

The attributes **MapName**, **PathName**, and **FullName** have been
added to allow the user to track the origin of each of the features that
came from different design files.

In the case of orphan and unnamed cells (served as BoundaryGeometry),
the graphic attributes of the first element in the sequence are used to
populate the graphic attributes of the feature. In case of named cells,
the graphic attributes of the cell header are used to populate the
graphic attributes of the feature.

For a sequence of complex shapes, the first of which is solid and
subsequent ones holes (served as BoundaryGeometry), the graphic
attributes of the first element in the sequence are used to populate the
graphic attributes of the feature.

### GeoMedia Style Property to GField Mapping {#geomedia-style-property-to-gfield-mapping .heading3}

The GFields used to set the various properties on StyleDefinition are
explained in the following table:

+-----------------------+-----------------------+-------------------------+
| GeoMedia style type   | Style property        | GFields / ABS           |
|                       |                       | expression used for the |
|                       |                       | property value          |
+-----------------------+-----------------------+-------------------------+
| Symbol style          | OverrideColor         | EntityColorRGB          |
|                       |                       |                         |
|                       | Size                  | ElementWeight\*26.45833 |
|                       |                       | (See Note below.)       |
+-----------------------+-----------------------+-------------------------+
| Simple Line Style     | Color                 | ElementColorRGB         |
|                       |                       |                         |
|                       | Width                 | ElementWeight\*26.45833 |
|                       |                       |                         |
|                       | SequenceType          | IF (ElementStyle\>=0    |
|                       |                       | AND ElementStyle\<=7,   |
|                       |                       | ElementStyle, 0)        |
+-----------------------+-----------------------+-------------------------+
| Fill style            | Color                 | ElementFillColorRGB     |
+-----------------------+-----------------------+-------------------------+
| Text style            | Color                 | EntityColorRGB          |
|                       |                       |                         |
|                       | FontName              | Font Name               |
|                       |                       |                         |
|                       | FontSize              | FontSizeHiMetric        |
|                       |                       |                         |
|                       |                       |                         |
+-----------------------+-----------------------+-------------------------+

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Concerning the
ElementWeight\*26.45833 field: GeoMedia's Style Definition expects the
Size of the Symbol Style, Width of the Simple Line style, and FontSize
of the Text style to be in HiMetric units. Hence the conversion is
needed to convert the value to HiMetric units

### Native-to-GDO Geometry Type Mapping {#native-to-gdo-geometry-type-mapping .heading3}

For 2D files, the Z coordinate is populated with the minimum Z value of
the range in the element header. If this value exceeds the threshold of
--1.8 billion, the Z coordinate is populated with a value of 0.0.  This
is because there cannot be NULL coordinates in the geometry blob. For 3D
design files, the actual Z coordinate will be served.

The following table identifies the mapping used when converting from
native geometry types to GDO geometry types.

+-----------------------+-----------------------+-----------------------------------------+
| **Native Geometry     | **Native Meaning**    | **GDO Geometry Type**                   |
| Type**                |                       |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Cell - named (Type 2) | A complex element     | OrientedPointGeometry/                  |
|                       | composed of a group   | TextPointGeometry/ CollectionGeometry.  |
|                       | of primitive or other |                                         |
|                       | complex elements that | This is served based on the *.ini* file |
|                       | is stored in a cell   | variables                               |
|                       | library for repeated  |                                         |
|                       | placement. This has a |                                         |
|                       | name associated with  |                                         |
|                       | it.                   |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Cell - orphaned (Type | A complex element     | BoundaryGeometry                        |
| 2)                    | composed of a group   |                                         |
|                       | of primitive or other |                                         |
|                       | complex elements that |                                         |
|                       | is stored in a cell   |                                         |
|                       | library for repeated  |                                         |
|                       | placement. This has   |                                         |
|                       | no name associated    |                                         |
|                       | with it and the hole  |                                         |
|                       | flag is set to TRUE.  |                                         |
|                       |                       |                                         |
|                       | Orphan cells of a     |                                         |
|                       | particular form       |                                         |
|                       | (composed only of     |                                         |
|                       | shape (type 6),       |                                         |
|                       | ellipse (type 15) or  |                                         |
|                       | complex shape (type   |                                         |
|                       | 12) elements - the    |                                         |
|                       | first element should  |                                         |
|                       | be solid and the rest |                                         |
|                       | holes) result in the  |                                         |
|                       | generation of         |                                         |
|                       | Boundary geometry.    |                                         |
|                       | Otherwise the cell    |                                         |
|                       | will be treated as a  |                                         |
|                       | named cell.           |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Cell - unnamed (Type  | Unnamed cells are     | BoundaryGeometry                        |
| 2)                    | identified by the     |                                         |
|                       | lack of a cell name   |                                         |
|                       | in the header. Since  |                                         |
|                       | there is no name,     |                                         |
|                       | there can be no       |                                         |
|                       | corresponding element |                                         |
|                       | in the cell library   |                                         |
|                       | and the hole flag     |                                         |
|                       | setting is            |                                         |
|                       | irrelevant.  They are |                                         |
|                       | handled the same way  |                                         |
|                       | as orphan cells.      |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Line (Type 3)         | An open graphic       | PolylineGeometry/OrientedPointGeometry. |
|                       | element composed of   |                                         |
|                       | points connected to   | In case of degenerate lines,            |
|                       | each other.           | OrientedPointGeometry is served.        |
+-----------------------+-----------------------+-----------------------------------------+
| LineString (Type 4)   | An open graphic       | PolylineGeometry                        |
|                       | element composed of   |                                         |
|                       | up to 100 line        |                                         |
|                       | segments connected at |                                         |
|                       | the vertices.         |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Shape (Type 6)        | Closed primitive      | PolygonGeometry                         |
|                       | element composed of   |                                         |
|                       | up to 100 linear      |                                         |
|                       | segments.             |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Ellipse (Type 15)     | Ellipse               | PolygonGeometry                         |
+-----------------------+-----------------------+-----------------------------------------+
| Arc (Type 16)         | A regularly curved    | PolylineGeometry/ArcGeometry            |
|                       | open element that has |                                         |
|                       | a constant radius     |  ArcGeometry is served for circular     |
|                       | around a single       | arcs.                                   |
|                       | center point.         |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Complex String (Type  | An open complex       | CompositePolylineGeometry               |
| 12)                   | element that is       |                                         |
|                       | formed from a series  |                                         |
|                       | of open elements,     |                                         |
|                       | such as lines, line   |                                         |
|                       | strings, and arcs.    |                                         |
+-----------------------+-----------------------+-----------------------------------------+
| Complex Shape (Type   | A closed complex      | CompositePolygonGeometry                |
| 14)                   | element formed from a |                                         |
|                       | series of open        | BoundaryGeometry is served for a        |
|                       | primitive elements.   | sequence of complex shapes, the first   |
|                       |                       | of which is solid and subsequent ones   |
|                       |                       | holes.                                  |
+-----------------------+-----------------------+-----------------------------------------+
| Curve (Type 11)       | Curve element         | CompositePolylineGeometry               |
+-----------------------+-----------------------+-----------------------------------------+
| Text (Type 17)        | Text element          | TextPointGeometry                       |
|                       |                       |                                         |
|                       |                       | The text will be served up in rich text |
|                       |                       | format, thus maintaining the text       |
|                       |                       | color, height, and width.               |
|                       |                       |                                         |
|                       |                       | The text justification and font are     |
|                       |                       | forced through the *.ini* variables     |
+-----------------------+-----------------------+-----------------------------------------+
| TextNode (Type 7)     | Multiple text         | TextPointGeometry (collection)          |
|                       | elements grouped in a |                                         |
|                       | complex element.      | The text will be served up in rich text |
|                       |                       | format, thus maintaining the text       |
|                       |                       | color, height, and width.               |
|                       |                       |                                         |
|                       |                       | The text justification and font are     |
|                       |                       | forced through the *.ini* variables.    |
+-----------------------+-----------------------+-----------------------------------------+
| Shared Cell (Type 35) | A cell whose elements | OrientedPointGeometry                   |
|                       | are stored only once  |                                         |
|                       | in the design file,   |                                         |
|                       | regardless of how     |                                         |
|                       | often the cell is     |                                         |
|                       | placed. Any change    |                                         |
|                       | made to one instance  |                                         |
|                       | of a shared cell is   |                                         |
|                       | reflected in all      |                                         |
|                       | instances of that     |                                         |
|                       | shared cell.          |                                         |
+-----------------------+-----------------------+-----------------------------------------+

### Mapping of GeoMedia Style Property {#mapping-of-geomedia-style-property .heading3}

#### GFields used {#gfields-used .heading4}

The GFields used to set the various properties on StyleDefinition are
explained in the following table:

+-----------------------+-----------------------+-------------------------+
| GeoMedia style type   | Style property        | GFields / ABS           |
|                       |                       | expression used for the |
|                       |                       | property value          |
+-----------------------+-----------------------+-------------------------+
| Symbol style          | OverrideColor         | EntityColorRGB          |
|                       |                       |                         |
|                       | Size                  | EntityWeightHiMetric    |
+-----------------------+-----------------------+-------------------------+
| Simple Line Style     | Color                 | EntityColorRGB          |
|                       |                       |                         |
|                       | Width                 | EntityWeightHiMetric    |
|                       |                       |                         |
|                       | SequenceType          | gmgroSequenceTypeCustom |
|                       |                       |                         |
|                       |                       | CustomSequence          |
+-----------------------+-----------------------+-------------------------+
| Fill style            | Color                 | Not supported           |
+-----------------------+-----------------------+-------------------------+
| Text style            | Color                 | EntityColorRGB          |
|                       |                       |                         |
|                       | FontName              | Font Name               |
|                       |                       |                         |
|                       | FontSize              | FontSizeHiMetric        |
|                       |                       |                         |
|                       |                       |                         |
+-----------------------+-----------------------+-------------------------+

#### Serving text: {#serving-text .heading4}

MicroStation text and textnode elements will be served in rich text
format with the color, size and font details read from the IGDS element.
The IGDS text/textnode element has the text height and width stored in
the design file in UORs. MicroStation saves its coordinates as 32-bit
integers. Accordingly, the design plane has 232 points in each
dimension. The distance between two adjacent points is the smallest
distance MicroStation can address. This distance is one positional unit
or unit of resolution (UOR) The mapping of the color, size and the font
details are explained below:

- **Font:** The font number of the IGDS element is mapped to the font
  name based on the *.ini* settings. The mapped font name is served in
  the rich text syntax, along with the actual text.  If no matching font
  is found, Arial is used as the default.
- **Size:** The text height of the IGDS element will be mapped to the
  font size of the rich text using the font scaling factor defined in
  the *.ini* file. The character scaling value (specified by
  \\charscalex, as a percentage of font size) will be calculated using
  the text height and text width.
- **Color:** If the MicroStation design file has the color table
  attached to it (this is determined by the presence of type 5 color
  table element in the design file), the color index stored in the
  element's display header is mapped to the RGB color using the color
  table. If no color table is attached to the design file (determined by
  the absence of type 5 color table element), the color index stored in
  the element's display header is mapped to the RGB color using the
  default color table delivered with the CAD-IGDS data server. In the
  absence of the type 5 color table element and the default color table
  file, the color is not served with the rich text.

The delivered MicroStation color table file *color.tbl* will be used by
the IGDS scanner.

### Limitations and issues {#limitations-and-issues .heading3}

The following is a limitation of the IGDS scanner:

- Custom line styles like Border, Center, and DashDot are not mapped to
  corresponding styles in GeoMedia (while serving the LegendEntry
  extension). These are instead mapped to Solid line style.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [CAD Server Schema](cadserverschema.htm){target="_self"}              |
|                                                                       |
| [AutoCAD Scanner](autocadscanner.htm){target="_self"}                 |
|                                                                       |
| [MicroStation Version 8                                               |
| Scanner](microstationversion8scanner.htm){target="_self"}             |
|                                                                       |
| [Error Handling](errorhandling.htm){target="_self"}                   |
|                                                                       |
| [Rich Text Format (RTF) Specification](rtfspec.htm){target="_self"}   |
+-----------------------------------------------------------------------+
