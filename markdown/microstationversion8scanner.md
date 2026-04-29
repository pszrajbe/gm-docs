#### MicroStation Version 8 Scanner {#t121452 .heading4}

### Native Data Model {#native-data-model .heading3}

#### Geometry Storage {#geometry-storage .heading4}

MicroStation v8 has graphical elements with same element types as in its
older versions. However the element definitions have changed to support
increased workspace, size of elements, and higher precision through
floating point coordinates. The storage format of the graphical elements
in the design file is not open to the user unlike in the older versions.

#### Geometry Indexing {#geometry-indexing .heading4}

There is no geometry indexing.

#### Attribute Storage {#attribute-storage .heading4}

Graphic attributes of each element are defined in the element header,
display header, and with the element. The data types of all graphic
attributes in v8 have been enhanced over the earlier versions to support
increased range.

Data linkage to the graphical elements is through the attribute offset
as in earlier versions. However, data linkages will not be read by the
v8 scanner.

#### Database Linkages {#database-linkages .heading4}

The linkage information is stored on the element in the design file.
When a database row is linked to a graphical element, attribute data, in
the form of an attribute linkage containing the MSLINK and entity
number, is written to the element. The entity number corresponds to the
table in the external databases (as defined in the MSCATALOG table). The
MSLINK value is a numeric value that corresponds to a row of data in the
table.

The linkages can be represented in an eight-word format (following the
format used in ODBC, Oracle, Informix and other database management
software) or a four-word format (the DMRS format). The eight-word format
contains the entity number in the fourth word and the MSLINK in the
fifth and sixth words. The four-word format contains the entity number
in the second word, the MSLINK in the third word, and the high order
byte in the fourth word. The database linkages are represented as
hexadecimal numbers.

##### Range of valid MSLINK values {#range-of-valid-mslink-values .heading5}

With the eight-word format, four bytes are available for storing the
MSLINK number: 0 to 2^32^--1

With the four-word format, three bytes are available for storing the
MSLINK number: 0 to 2^24^--1

#### Fonts {#fonts .heading4}

Fonts are not embedded in the design file. MicroStation v8 supports
TrueType and AutoCAD SHX fonts natively, along with the traditional
MicroStation fonts (stored in the resource file \"font.rsc"). Each font
type has a specific font number range, as follows:

- MicroStation fonts: 0-255
- AutoCAD SHX fonts: 512- 1023
- TrueType fonts: 1024-65535

The underline and italic qualifiers for a particular text element are
stored along with the text element as user data linkages.

### Versions and Variations {#versions-and-variations .heading3}

This data server is designed to support MicroStation versions 8.0 and
8.1.

### Native-to-GDO Field Type Mapping {#native-to-gdo-field-type-mapping .heading3}

The following table identifies the native field types.

+--------------------------+-----------------------+-----------------------+
| **Native Field Name, as  | **Native Field        | **Can this graphic    |
| exposed in the csd       | Meaning**             | attribute be used to  |
| file**                   |                       | set criteria?**       |
+--------------------------+-----------------------+-----------------------+
| CellName                 | The name of the       | Yes                   |
|                          | MicroStation Cell     |                       |
|                          | element.              |                       |
+--------------------------+-----------------------+-----------------------+
| CellScaleX               | Specifies the scale   | Yes                   |
|                          | factor along the      |                       |
|                          | x-axis. This is       |                       |
|                          | applicable only to    |                       |
|                          | elements of Type 2    |                       |
|                          | (cell) and Type 35    |                       |
|                          | (shared cell          |                       |
|                          | instance).            |                       |
+--------------------------+-----------------------+-----------------------+
| CellScaleY               | Specifies the scale   | Yes                   |
|                          | factor along the      |                       |
|                          | y-axis. This is       |                       |
|                          | applicable only to    |                       |
|                          | elements of Type 2    |                       |
|                          | (cell) and Type 35    |                       |
|                          | (shared cell          |                       |
|                          | instance).            |                       |
+--------------------------+-----------------------+-----------------------+
| CellScaleZ               | Specifies the scale   | Yes                   |
|                          | factor along the      |                       |
|                          | z-axis. This is       |                       |
|                          | applicable only to    |                       |
|                          | elements of Type 2    |                       |
|                          | (cell) and Type 35    |                       |
|                          | (shared cell          |                       |
|                          | instance).            |                       |
+--------------------------+-----------------------+-----------------------+
| ElementColor             | Symbology. Color of   | Yes                   |
|                          | element. Similar to   |                       |
|                          | style of element.     |                       |
+--------------------------+-----------------------+-----------------------+
| ElementId                | Unique ID of the      | No                    |
|                          | element, which is     |                       |
|                          | persistent throughout |                       |
|                          | the life of the       |                       |
|                          | *.dgn* file.          |                       |
|                          |                       |                       |
|                          | Every element in      |                       |
|                          | *.dgn* file has       |                       |
|                          | unique ID (Int64).    |                       |
|                          | Though there is no    |                       |
|                          | equivalent GDO field  |                       |
|                          | Type, this attribute  |                       |
|                          | needs to be exposed.  |                       |
+--------------------------+-----------------------+-----------------------+
| ElementLevelName         | Named level. Levels   | Yes                   |
|                          | are similar to        |                       |
|                          | transparent overlays  |                       |
|                          | that can be put       |                       |
|                          | together to form a    |                       |
|                          | complete drawing.     |                       |
|                          | Levels are stored as  |                       |
|                          | Int 32 values. User   |                       |
|                          | interacts only as     |                       |
|                          | named values.         |                       |
|                          | Name/value pairs are  |                       |
|                          | stored as level table |                       |
|                          | elements. When a      |                       |
|                          | *.dgn* file is        |                       |
|                          | created there is one  |                       |
|                          | level named as        |                       |
|                          | \"default\".          |                       |
+--------------------------+-----------------------+-----------------------+
| ElementLevelNumber       | Level Number in which | Yes.                  |
|                          | the element resides.  |                       |
|                          |                       | If criteria is set on |
|                          |                       | both level name and   |
|                          |                       | on level number,      |
|                          |                       | elements that have    |
|                          |                       | either matching level |
|                          |                       | name or matching      |
|                          |                       | level number will be  |
|                          |                       | returned. This is     |
|                          |                       | because level number  |
|                          |                       | or level name         |
|                          |                       | actually mean the     |
|                          |                       | same thing.           |
+--------------------------+-----------------------+-----------------------+
| ElementStyle             | Symbology. Style of   | Yes                   |
|                          | an element. Stored as |                       |
|                          | Int32 value. Each     |                       |
|                          | level can have a      |                       |
|                          | default style set.    |                       |
|                          | The style of an       |                       |
|                          | element can be        |                       |
|                          | independently set or  |                       |
|                          | \"by level\". If set  |                       |
|                          | to \"by level\" the   |                       |
|                          | default symbology     |                       |
|                          | settings of the level |                       |
|                          | in which the element  |                       |
|                          | lies get attributed   |                       |
|                          | to this element.      |                       |
|                          |                       |                       |
|                          | The values 0 to 7     |                       |
|                          | represent the         |                       |
|                          | following line        |                       |
|                          | styles.               |                       |
|                          |                       |                       |
|                          | 0 - Solid             |                       |
|                          |                       |                       |
|                          | 1 - Dotted            |                       |
|                          |                       |                       |
|                          | 2 - Medium Dash       |                       |
|                          |                       |                       |
|                          | 3 - Long Dash         |                       |
|                          |                       |                       |
|                          | 4 - Dot Dash          |                       |
|                          |                       |                       |
|                          | 5 - Short Dash        |                       |
|                          |                       |                       |
|                          | 6 - Dash Double Dot   |                       |
|                          |                       |                       |
|                          | 7 - Long Dash Short   |                       |
|                          | Dash                  |                       |
+--------------------------+-----------------------+-----------------------+
| ElementType              | Type of element       | Yes                   |
+--------------------------+-----------------------+-----------------------+
| ElementWeight            | Symbology. Weight of  | Yes                   |
|                          | element in pixels.    |                       |
|                          | Similar to style of   |                       |
|                          | element.              |                       |
+--------------------------+-----------------------+-----------------------+
| ElementZ                 | Specifies the Z       | No                    |
|                          | coordinate value      |                       |
|                          | associated with the   |                       |
|                          | element in a 2D or 3D |                       |
|                          | design file. This     |                       |
|                          | will be the minimum Z |                       |
|                          | value of the range of |                       |
|                          | the element.          |                       |
|                          |                       |                       |
|                          | For 2D *.dgn* files,  |                       |
|                          | if the minimum Z of   |                       |
|                          | the range of the      |                       |
|                          | element exceeds the   |                       |
|                          | threshold of --1.8    |                       |
|                          | billion, a NULL will  |                       |
|                          | be served.            |                       |
+--------------------------+-----------------------+-----------------------+
| EntityNumber             | This corresponds to   | Yes                   |
|                          | the entitynum column  |                       |
|                          | in the MSCATALOG row  |                       |
|                          | for a particular      |                       |
|                          | table. This contains  |                       |
|                          | the entity number of  |                       |
|                          | the table. The entity |                       |
|                          | number is a positive  |                       |
|                          | integer from 1 to     |                       |
|                          | 65535 that uniquely   |                       |
|                          | identifies the table  |                       |
|                          | to the database; each |                       |
|                          | table referenced by a |                       |
|                          | design file must have |                       |
|                          | a unique entity       |                       |
|                          | number.               |                       |
+--------------------------+-----------------------+-----------------------+
| FontNumber               | Specifies the font    | Yes                   |
|                          | number of the         |                       |
|                          | MicroStation v8 text  |                       |
|                          | element.              |                       |
+--------------------------+-----------------------+-----------------------+
| FullName                 | Specifies name of the | No                    |
|                          | map file with its     |                       |
|                          | path. This is not an  |                       |
|                          | attribute of the      |                       |
|                          | MicroStation element. |                       |
+--------------------------+-----------------------+-----------------------+
| GraphicGroupNumber       | Specifies the number  | Yes                   |
|                          | associated with a     |                       |
|                          | graphic group         |                       |
+--------------------------+-----------------------+-----------------------+
| GraphicTextString        | This field is not the | No                    |
|                          | attribute of a        |                       |
|                          | MicroStation element  |                       |
|                          | header. This field is |                       |
|                          | used to populate the  |                       |
|                          | text value associated |                       |
|                          | with a text element   |                       |
|                          | as a gdbText field.   |                       |
+--------------------------+-----------------------+-----------------------+
| GraphicTextStringMemo    | This field is not the | No                    |
|                          | attribute of a        |                       |
|                          | MicroStation element  |                       |
|                          | header. This field is |                       |
|                          | used to populate the  |                       |
|                          | text value associated |                       |
|                          | with a text element   |                       |
|                          | as a gdbMemo field.   |                       |
+--------------------------+-----------------------+-----------------------+
| GraphicTextJustification | This field is not the | No                    |
|                          | attribute of a        |                       |
|                          | MicroStation element  |                       |
|                          | header. This field is |                       |
|                          | used to populate the  |                       |
|                          | justification value   |                       |
|                          | associated with the   |                       |
|                          | text element.         |                       |
|                          |                       |                       |
|                          | The possible          |                       |
|                          | justification values  |                       |
|                          | are                   |                       |
|                          |                       |                       |
|                          | LeftTop - 0,          |                       |
|                          |                       |                       |
|                          | LeftCenter - 1,       |                       |
|                          |                       |                       |
|                          | LeftBottom - 2,       |                       |
|                          |                       |                       |
|                          | CenterTop - 6,        |                       |
|                          |                       |                       |
|                          | CenterCenter - 7,     |                       |
|                          |                       |                       |
|                          | CenterBottom - 8,     |                       |
|                          |                       |                       |
|                          | RightTop - 12,        |                       |
|                          |                       |                       |
|                          | RightCenter - 13,     |                       |
|                          |                       |                       |
|                          | RightBottom - 14      |                       |
+--------------------------+-----------------------+-----------------------+
| ID                       | This is not an        | No                    |
|                          | attribute of the      |                       |
|                          | MicroStation element. |                       |
|                          | This is used to serve |                       |
|                          | as the primary key    |                       |
|                          | for the CAD data      |                       |
|                          | server. This is an    |                       |
|                          | auto number field     |                       |
|                          | generated by the      |                       |
|                          | server and is hidden  |                       |
|                          | from the client,      |                       |
|                          | GeoMedia              |                       |
+--------------------------+-----------------------+-----------------------+
| MapName                  | Specifies name of the | No                    |
|                          | map file in which the |                       |
|                          | element is present.   |                       |
|                          | This is not an        |                       |
|                          | attribute of the      |                       |
|                          | MicroStation element. |                       |
+--------------------------+-----------------------+-----------------------+
| ModelName                | Model is a named set  | Yes                   |
|                          | of elements in a      |                       |
|                          | *.dgn* file. A *.dgn* |                       |
|                          | file can have         |                       |
|                          | multiple models. When |                       |
|                          | a *.dgn* file is      |                       |
|                          | created, a model by   |                       |
|                          | name \"default\" is   |                       |
|                          | created. A model can  |                       |
|                          | be placed as a cell   |                       |
|                          | or attached as a      |                       |
|                          | reference.            |                       |
|                          |                       |                       |
|                          | Every element in the  |                       |
|                          | *.dgn* file belongs   |                       |
|                          | to a specific model   |                       |
|                          | or to a default       |                       |
|                          | model.                |                       |
+--------------------------+-----------------------+-----------------------+
| OccurrenceNumber         | Specifies the row of  | Yes                   |
|                          | the database table    |                       |
|                          | that is linked to the |                       |
|                          | element. Valid values |                       |
|                          | are 0 to (2^32^-1).   |                       |
+--------------------------+-----------------------+-----------------------+
| PathName                 | Specifies path of the | No                    |
|                          | map file in which the |                       |
|                          | element is present.   |                       |
|                          | This is not an        |                       |
|                          | attribute of the      |                       |
|                          | MicroStation element. |                       |
+--------------------------+-----------------------+-----------------------+
| TextHeight               | Specifies the height  | Yes                   |
|                          | of the text           |                       |
|                          | characters in the     |                       |
|                          | text element in       |                       |
|                          | decimal master design |                       |
|                          | file units of the     |                       |
|                          | corresponding design  |                       |
|                          | file.                 |                       |
+--------------------------+-----------------------+-----------------------+
| TextWidth                | Specifies the width   | Yes                   |
|                          | of the text character |                       |
|                          | in the text element   |                       |
|                          | in decimal master     |                       |
|                          | design file units of  |                       |
|                          | the corresponding     |                       |
|                          | design file.          |                       |
+--------------------------+-----------------------+-----------------------+
| ElementColorRGB          | This field is used to | No                    |
|                          | populate the element  |                       |
|                          | color as RGB value.   |                       |
+--------------------------+-----------------------+-----------------------+
| ElementFillColorRGB      | This field is used to | No                    |
|                          | populate the element  |                       |
|                          | fill color as RGB     |                       |
|                          | value.                |                       |
+--------------------------+-----------------------+-----------------------+
| FontName                 | This field is used to | No                    |
|                          | populate the font     |                       |
|                          | name used while       |                       |
|                          | serving text          |                       |
|                          | geometry. The font    |                       |
|                          | name is retrieved by  |                       |
|                          | reading the INI       |                       |
|                          | parameters.           |                       |
+--------------------------+-----------------------+-----------------------+
| FontSizeHiMetric         | This field is used to | No                    |
|                          | populate the fontsize |                       |
|                          | of the text element   |                       |
|                          | in HiMetric units.    |                       |
|                          | This value is         |                       |
|                          | calculated by         |                       |
|                          | multiplying the text  |                       |
|                          | height with a value   |                       |
|                          | of                    |                       |
|                          | (35.27777777777775)   |                       |
|                          | and the font scaling  |                       |
|                          | factor as mentioned   |                       |
|                          | in the INI file.      |                       |
+--------------------------+-----------------------+-----------------------+

In the case of orphan and unnamed cells (served as BoundaryGeometry),
the graphic attributes (GraphicGroupNumber, ElementLevelName,
ElementLevelNumber, ElementStyle, ElementWeight, and ElementColor) of
the first element in the sequence will be used to populate the graphic
attributes of the feature and to set the criteria. In case of named
cells, the graphic attributes of the cell header will be used.

For a sequence of complex shapes, the first of which is solid and
subsequent ones holes, (served as BoundaryGeometry), the graphic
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

### Database Attributes {#database-attributes .heading3}

The database attributes are served using the existing CAD ODBC scanner.
The ODBC scanner will read the database attributes from the external
database table bases on the values of the EntityNumber and
OccurrenceNumber fields populated by the graphics scanner.

For the data server to serve the database attributes for a
database-linked feature class, at least one of the linkage attributes
(EntityNumber/OccurrenceNumber) must be exposed in the *.csd* file, and
the database linkage attribute (EntityNumber) should be used in setting
the criteria.

If neither entity number nor occurrence number participates in the
feature class definition (criteria), and if the element has one or more
linkages, then the EntityNumber and OccurrenceNumber fields are
populated with the first linkage values.

### Non-Graphic Attributes {#non-graphic-attributes .heading3}

#### Support for Tags {#support-for-tags .heading4}

The tag elements come as name-value pairs, and the data type of the TAG
is not specified. The user has to update the .csd file with the list of
exposed TAGs (TAG name and type). If a TAG (as defined in the .csd file)
is not associated with a particular element, the data server will
populate the GField value of that record with NULL value. Similarly, the
data server will populate all the GField values (for TAGs) of non-block
entity records with NULL values. The TAGs are determined by their names.
Unnamed TAGs are not supported.

### Native-to-GDO Geometry Type Mapping {#native-to-gdo-geometry-type-mapping .heading3}

For 2D design files, the Z coordinate is populated with the minimum Z
value of the range of the element. If this value exceeds the threshold
of --1.8 billion, the Z coordinate is populated with a value of 0. This
is because there cannot be NULL coordinates in the geometry blob.

For 3D design files, the actual Z coordinate will be served.

The following table identifies the mapping used when converting from
native geometry types to GDO geometry types.

+-----------------------+-----------------------+---------------------------+
| **Native Geometry     | **Native Meaning**    | **GDO Geometry Type**     |
| Type**                |                       |                           |
+-----------------------+-----------------------+---------------------------+
| Cell - named (Type 2) | A complex element     | OrientedPointGeometry /   |
|                       | composed of a group   | TextPointGeometry /       |
|                       | of primitive or other | CollectionGeometry.       |
|                       | complex elements that |                           |
|                       | is stored in a cell   | This is served based on   |
|                       | library for repeated  | the *.ini* file variables |
|                       | placement. This has a |                           |
|                       | name associated with  |                           |
|                       | it. Hole flag for the |                           |
|                       | cell is set to false. |                           |
|                       |                       |                           |
|                       | Orphan / shared cells |                           |
|                       | can also be           |                           |
|                       | constituent elements. |                           |
|                       |                       |                           |
|                       | Incorrectly           |                           |
|                       | constructed orphan    |                           |
|                       | cells will be treated |                           |
|                       | as a named cell.      |                           |
|                       |                       |                           |
|                       | Nested cells are also |                           |
|                       | supported.            |                           |
+-----------------------+-----------------------+---------------------------+
| Cell - orphaned (Type | A complex element     | BoundaryGeometry          |
| 2)                    | composed of a group   |                           |
|                       | of primitive or other |                           |
|                       | complex elements for  |                           |
|                       | repeated placement.   |                           |
|                       | This has a name       |                           |
|                       | associated with it    |                           |
|                       | but the hole flag is  |                           |
|                       | set to TRUE -         |                           |
|                       | indicating that there |                           |
|                       | is no corresponding   |                           |
|                       | element in the cell   |                           |
|                       | library.              |                           |
|                       |                       |                           |
|                       | Orphan cells of a     |                           |
|                       | particular form       |                           |
|                       | (composed only of     |                           |
|                       | shape (type 6),       |                           |
|                       | ellipse (type 15) or  |                           |
|                       | complex shape (type   |                           |
|                       | 12) elements - the    |                           |
|                       | first element should  |                           |
|                       | be solid and the rest |                           |
|                       | holes) result in the  |                           |
|                       | generation of         |                           |
|                       | Boundary geometry.    |                           |
|                       | Otherwise the cell    |                           |
|                       | will be treated as a  |                           |
|                       | named cell.           |                           |
+-----------------------+-----------------------+---------------------------+
| Cell  - unnamed (Type | Unnamed cells are     | BoundaryGeometry          |
| 2)                    | identified by the     |                           |
|                       | lack of a cell name   |                           |
|                       | in the header. Since  |                           |
|                       | there is no name,     |                           |
|                       | there can be no       |                           |
|                       | corresponding element |                           |
|                       | in the cell library   |                           |
|                       | and the hole flag     |                           |
|                       | setting is            |                           |
|                       | irrelevant.  They are |                           |
|                       | to be handled the     |                           |
|                       | same way as orphan    |                           |
|                       | cells (if the form is |                           |
|                       | appropriate, create a |                           |
|                       | boundary geometry,    |                           |
|                       | otherwise treat as a  |                           |
|                       | named cell).          |                           |
+-----------------------+-----------------------+---------------------------+
| Line (Type 3)         | An open graphic       | PolylineGeometry /        |
|                       | element composed of 2 | OrientedPointGeometry     |
|                       | points connected to   |                           |
|                       | each other.           | In case of degenerate     |
|                       |                       | lines,                    |
|                       |                       | OrientedPointGeometry is  |
|                       |                       | served                    |
+-----------------------+-----------------------+---------------------------+
| LineString (Type 4)   | An open graphic       | PolylineGeometry          |
|                       | element composed of   |                           |
|                       | line segments         |                           |
|                       | connected at the      |                           |
|                       | vertices. A line      |                           |
|                       | string element can    |                           |
|                       | have a maximum of     |                           |
|                       | 5000 vertices. If     |                           |
|                       | more than 5000        |                           |
|                       | vertices are defined, |                           |
|                       | a complex chain       |                           |
|                       | consisting of one or  |                           |
|                       | more line string      |                           |
|                       | elements is created.  |                           |
+-----------------------+-----------------------+---------------------------+
| Shape (Type 6)        | Closed primitive      | PolygonGeometry           |
|                       | element composed of   |                           |
|                       | up to 100 linear      |                           |
|                       | segments.             |                           |
+-----------------------+-----------------------+---------------------------+
| TextNode (Type 7)     | Multiple text         | GeometryCollection        |
|                       | elements grouped in a | (TextPointGeometry) /     |
|                       | complex element.      | TextPointGeometry         |
|                       |                       |                           |
|                       | When a text is placed | If the text node is       |
|                       | in MicroStation V8    | composed of only          |
|                       | product \"along       | single-character and zero |
|                       | element,\" a text     | length text elements;     |
|                       | node is placed with   | then it is served as a    |
|                       | each letter of the    | composite text            |
|                       | text string placed as | collection. For this, the |
|                       | an independent text   | options field of each     |
|                       | (Type 17) element.    | text blob is set to       |
|                       |                       | gptCompositeText (0x01).  |
|                       |                       |                           |
|                       |                       |                           |
|                       |                       |                           |
|                       |                       | See the SERVE TEXTNODE AS |
|                       |                       | MULTILINE TEXT INI        |
|                       |                       | keyword section for more  |
|                       |                       | details.                  |
|                       |                       |                           |
|                       |                       |                           |
+-----------------------+-----------------------+---------------------------+
| Curve (Type 11)       | Curve element         | PolylineGeometry          |
|                       |                       | (Stroked)                 |
+-----------------------+-----------------------+---------------------------+
| Complex String (Type  | An open complex       | CompositePolylineGeometry |
| 12)                   | element that is       |                           |
|                       | formed from a series  |                           |
|                       | of open elements,     |                           |
|                       | such as lines, line   |                           |
|                       | strings, and arcs.    |                           |
+-----------------------+-----------------------+---------------------------+
| Complex Shape (Type   | A closed complex      | CompositePolygonGeometry  |
| 14)                   | element formed from a |                           |
|                       | series of open        | BoundaryGeometry is       |
|                       | primitive elements.   | served for a sequence of  |
|                       |                       | complex shapes, the first |
|                       |                       | of which is solid and     |
|                       |                       | subsequent ones holes.    |
+-----------------------+-----------------------+---------------------------+
| Ellipse (Type 15)     | MicroStation Ellipse  | PolygonGeometry           |
|                       | (Type 15)             |                           |
+-----------------------+-----------------------+---------------------------+
| Arc (Type 16)         | Regularly curved open | Stroked PolylineGeometry  |
|                       | element that has a    | for elliptical arcs /     |
|                       | constant radius       | ArcGeometry for circular  |
|                       | around a single       | arcs                      |
|                       | center point.         |                           |
+-----------------------+-----------------------+---------------------------+
| Text (Type 17)        | Text string element   | TextPointGeometry         |
+-----------------------+-----------------------+---------------------------+
| Point string (Type    | A string of points    | GeometryCollection        |
| 22)                   | with each point       | (OrientedPointGeometry)   |
|                       | associated with       |                           |
|                       | orientation. The      |                           |
|                       | points will be        |                           |
|                       | assigned zero         |                           |
|                       | orientation.          |                           |
+-----------------------+-----------------------+---------------------------+
| Shared Cell (Type 35) | A cell whose elements | OrientedPointGeometry /   |
|                       | are stored only once  | TextPointGeometry /       |
|                       | in the design file,   | CollectionGeometry.       |
|                       | regardless of how     |                           |
|                       | often the cell is     | This is served based on   |
|                       | placed. Any change    | the *.ini* file variables |
|                       | made to a shared cell |                           |
|                       | is reflected in all   |                           |
|                       | instances of that     |                           |
|                       | shared cell.          |                           |
|                       |                       |                           |
|                       | Orphan, named and     |                           |
|                       | shared cells can also |                           |
|                       | be constituent        |                           |
|                       | elements.             |                           |
+-----------------------+-----------------------+---------------------------+
| All other             |                       | Not supported.            |
| MicroStation V8       |                       |                           |
| types, like           |                       |                           |
| Multiline, Cone,      |                       |                           |
| Surface, Solid,       |                       |                           |
| Bspline, Dimensions,  |                       |                           |
| Raster, etc.          |                       |                           |
+-----------------------+-----------------------+---------------------------+

### Serving Text {#serving-text .heading3}

MicroStation text and text node elements will be served in rich text
format with the color, size, and font details read from the MicroStation
element. The MicroStation text/text node element has the text height and
width stored in the design file in UORs. The mapping of the color, size,
and the front details are explained below:

**Font:** For MicroStation fonts, the font number of the MicroStation
text element is mapped using the FONT NUMBER mapping specified in the
*.ini* file. For AutoCAD SHX fonts, the font is mapped using the FONT
NAME mapping specified in the *.ini* file. If no matching font is found,
Arial is used as the default.

**Size:** The text height of the MicroStation text element will be
mapped to the font size of the rich text using the font scaling factor
defined in the *.ini* file. The character scaling value (specified by
\\charscalex, as a percentage of font size) will be calculated using the
text height and text width.

**Color**: If the MicroStation design file has the color table attached
to it, the color index of the text element is mapped to the RGB color
using the color table. If no color table is attached to the design file,
the color index stored in the element\'s display header is mapped to the
RGB color using the default color table delivered with GeoMedia. In the
absence of the type 5 color table element and the default color table
file, the color is not served with the rich text.

### Limitations and issues {#limitations-and-issues .heading3}

The following are the limitations of the MicroStation V8 scanner:

- Multiple database linkages and multiple databases are not supported.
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
| [IGDS Scanner](igdsscanner.htm){target="_self"}                       |
|                                                                       |
| [Error Handling](errorhandling.htm){target="_self"}                   |
|                                                                       |
| [Rich Text Format (RTF) Specification](rtfspec.htm){target="_self"}   |
+-----------------------------------------------------------------------+
