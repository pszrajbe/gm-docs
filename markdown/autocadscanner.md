#### AutoCAD Scanner {#t121448 .heading4}

The CAD Data Server provides an interface for serving data from CAD
warehouses. The AutoCAD graphic scanner reads the AutoCAD files. The
AutoCAD scanner is capable of reading *.dwg* and *.dxf* files. The
AutoCAD graphic scanner reads the graphic elements from the drawing
files. The CAD ODBC scanner reads the database records (if there are any
database linkages exposed).

### Native Data Model {#native-data-model .heading3}

#### Geometry Storage {#geometry-storage .heading4}

The geometry is stored in the AutoCAD drawing files (in *.dwg* or *.dxf*
format).

##### Text entities {#text-entities .heading5}

Text is stored as either TEXT or MTEXT entity.

**Font:** AutoCAD stores the font name along with the text as rich text.
Both TrueType^®^ fonts and AutoCAD compiled shape (SHX) fonts are
supported. TrueType^®^ fonts are stored in rtf by font family name.
AutoCAD compiled shape (SHX) fonts are stored by the name of the file in
which the fonts are stored.

**Example:**

- If a true type font is used, the text string will be stored as:
- {\\fTimes New Roman\|b1\|i1\|c0\|p18;\\L\\C2;This is sample text}
- which corresponds to \"This is sample text\" (Times New Roman, Bold,
  Italic, Underline)
- If an AutoCAD font is used, the text string will be stored as:
- {\\Fitalic.shx;\\LThis is sample text}

The bold and italic qualifiers are available only for the TrueType
fonts.

**Text Height:** AutoCAD text entities have the text height stored along
with the entity. Text height determines the size in drawing units of the
letters in the font used. Except in TrueType fonts, the value usually
represents the size of the uppercase letters.

For TrueType fonts, the value specified for text height represents the
height of a capital letter plus an ascent area reserved for accent marks
and other marks used in non- English languages. The relative portion of
text height that is assigned to capital letters and ascent characters is
determined by the font designer at the time the font is designed;
consequently, it varies from font to font. In addition to the height of
a capital letter and the ascent area that make up the text height
specified by the user, TrueType fonts have a descent area for portions
of characters that extend below the text insertion line, for example,
*y*, *j*, *p*, *g*, and *q*.

**Color:** Each color is identified by an AutoCAD Color Index (ACI)
number, an integer from 1 through 255. Standard color names are
available only for colors 1 to 7. The colors are assigned as follows: 1
Red, 2 Yellow, 3 Green, 4 Cyan, 5 Blue, 6 Magenta, 7 White/Black. The
gray shades are color numbers 250 through 255. A logical color (BYLAYER
or BYBLOCK) specifies a color whose value depends either on the color of
the layer on which the text resides, or on the color of the block to
which the text belongs. Color is also used as a way to indicate line
weight for color-dependent plotting.

#### Attribute Storage {#attribute-storage .heading4}

There are several different ways to store attribute information in
drawing files and to link the drawing file entities to external
attributes. AutoCAD does not define any particular standard.

There are three predominant ways of storing database attributes in
AutoCAD drawing files:

##### TAGs {#tags .heading5}

TAGs or block attributes are the attributes associated with a block
instance. The TAGs come with a name-value pair. The set of TAGs used for
one drawing entity can differ from that used for another entity of the
same drawing file.

##### Database links {#database-links .heading5}

AutoCAD can be used to associate data contained in an external database
table with AutoCAD graphical objects through the process of linking.
*Links* are pointers to a database table that reference data from one or
more records in that table. The drawing file stores the link information
of the external database as an ASE (AutoCAD SQL Extension™) extended
data associated with the entity. The extended data object has the link
details and the value of the link field. All the link information is
stored in the drawing file. There can be multiple links defined in the
drawing file. The link format specifies the path to the database table
used by the link and differs in various versions of AutoCAD, as
specified by the fields given below

**Link format in R12**

- DBMS - specifies the database management system used by the link.
- Database - specifies the database used by the link.
- Table - specifies the table used by the link.

**Link Format in R13 and R14**

- Environment - specifies the environment used by the link.
- Catalog - specifies the catalog used by the link.
- Schema - specifies the schema used by the link.
- Table - specifies the table used by the link.
- Link Path Name - specifies the link path name used by the link.

**Link Format in AutoCAD 2000 and later**

- Data Source - specifies the data source for the link.
- Catalog - specifies the catalog for the link.
- Schema - specifies the schema for the link.
- Table - specifies the table for the link.
- Link Template - specifies the link template for the link.

##### Extended data {#extended-data .heading5}

Extended data can contain proprietary information of any application,
and thus can be used for storing the database attributes by a particular
application.

### Versions and Variations {#versions-and-variations .heading3}

AutoCAD Scanner supports DWG and DXF files from versions 2.5 through 14,
2004, 2005, 2007, 2008, 2010, 2013, and 2018 of AutoCAD.

AutoCAD scanner uses "Teigha™ for .dwg files" library (from Open Design
Alliance™) version 2019 Update2.

### Native-to-GDO Field Type Mapping {#native-to-gdo-field-type-mapping .heading3}

#### Graphic attributes {#graphic-attributes .heading4}

The following table identifies the native field types.

  ----------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Native Field Name as exposed in the .csd file   Native Field Meaning
  BlockName                                       The name of the AutoCAD block
  EntityColor                                     The color for an entity
  EntityHandle                                    This is not an attribute of the AutoCAD entity. This is an ID that uniquely identifies an entity in a *.dwg* file.
  EntityIsVisible                                 Whether the entity is visible
  EntityType                                      The type of the entity
  FullName                                        This is not an attribute of the AutoCAD entity. This specifies the name of the map file along with its path.
  HasExtendedData                                 Whether entity has extended data
  ID                                              This is not an attribute of the AutoCAD entity. This field serves as the primary key for the CAD data server.
  LayerIsFrozen                                   Whether layer is frozen
  LayerIsLocked                                   Whether layer is locked
  LayerIsOn                                       Whether layer is on
  LayerName                                       The name of an AutoCAD Layer
  LineTypeName                                    The name of the line type
  MapName                                         This is not an attribute of the AutoCAD entity. This specifies the name of the map file.
  PathName                                        This is not an attribute of the AutoCAD entity. This specifies the path of the map file.
  Rotation                                        Rotation (applicable only for block entities)
  ScaleX                                          Scaling along the X-axis (applicable only for block entities)
  ScaleY                                          Scaling along the Y-axis (applicable only for block entities)
  ScaleZ                                          Scaling along the Z-axis (applicable only for block entities)
  TextJustification                               How is the Text justified-left, right or center
  EntityColorRGB                                  This field is used to populate the EntityColor as RGB value. This field is used for the LE extension.
  EntityWeightHiMetric                            This field is used to populate the weight of an entity in HiMetric units. This field is used for the LE extension. The native line weight of the entity can be in mm or inches.
  CustomSequence                                  This field is used to populate the scaled dash-gap lengths of the line type in HiMetric as a sequence. Only simple linetypes, that is, patterns having any sequence of dash, dot, gap are supported by the scanner. The linetype definition is available with the drawing file.
  FontSizeHiMetric                                This field is used to populate the font size of the text element in HiMetric units. This value is calculated by multiplying the text height with a value of (35.27777777777775) and the font scaling factor as mentioned in the INI file.
  ----------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Mapping of GeoMedia Style Property {#mapping-of-geomedia-style-property .heading3}

#### GFields used {#gfields-used .heading4}

The GFields used to set the various properties on StyleDefinition are
explained in the following table:

+-----------------------+-----------------------+---------------------------+
| GeoMedia style type   | Style property        | GFields / ABS expression  |
|                       |                       | used for the property     |
|                       |                       | value                     |
+-----------------------+-----------------------+---------------------------+
| Symbol style          | OverrideColor         | EntityColorRGB            |
|                       |                       |                           |
|                       | Size                  | EntityWeightHiMetric      |
+-----------------------+-----------------------+---------------------------+
| Simple Line Style     | Color                 | EntityColorRGB            |
|                       |                       |                           |
|                       | Width                 | EntityWeightHiMetric      |
|                       |                       |                           |
|                       | SequenceType          | *gmgroSequenceTypeCustom* |
|                       |                       |                           |
|                       | CustomSequence (See   | CustomSequence            |
|                       | Note below.)          |                           |
+-----------------------+-----------------------+---------------------------+
| Fill style            | Color                 | Not supported             |
+-----------------------+-----------------------+---------------------------+
| Text style            | Color                 | EntityColorRGB            |
|                       |                       |                           |
|                       | FontName              | Font Name                 |
|                       |                       |                           |
|                       | FontSize              | FontSizeHiMetric          |
|                       |                       |                           |
|                       |                       |                           |
+-----------------------+-----------------------+---------------------------+

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Concerning the CustomSequence
style property: While honoring simple linetypes, linetype scaling
defined in the drawing file is taken into consideration. The dash length
and gap lengths of a particular pattern can be defined either in inches
or in mm (in the linetype definition).

#### Non-graphic attributes {#non-graphic-attributes .heading4}

The non-graphic attribute types detailed in the next two sections are
supported.

#### Support for block attributes {#support-for-block-attributes .heading4}

The block attributes come as name-value pairs and the data type of the
TAG is not specified. The user has to update the *.csd* file with the
list of exposed TAGs (TAG name and type). If a TAG (as defined in the
*.csd* file) is not associated with a particular entity, the data server
will populate the **GField** value of that record with NULL value.
Similarly, the data server will populate all the **GField** values (for
TAGs) of non-block entity records with NULL values. The TAGs are
determined by their names. Unnamed TAGs are not supported.

##### Support for database links {#support-for-database-links .heading5}

Define CAD Server Schema File supports AutoCAD database links. If the
*.csd* file does not contain the link details, the AutoCAD graphic
scanner will read the associated table name and the link field name from
the first link template of the drawing file.

In order to serve the database linkages, you must supply the following:

- DSN information of the external database - the connect string
  (mandatory)
- Name of the link table for a particular feature class (optional)
- Name of the link field for a particular feature class (optional)

If you do not specify the values for the above optional parameters
(**DBTableName** and **DBLinkFieldName**) in the *.csd* file, the first
link template definition encountered will be used to populate the
database attributes.

The scanner does not do any validation to verify that the link template
matches with the table name and the field name specified in the *.csd*
file. The scanner will populate the database field values of a
particular record with NULL value in the following cases:

- If a particular entity has no link value
- If there is no record in the database table that matches the link
  field value

### Native-to-GDO Geometry Type Mapping {#native-to-gdo-geometry-type-mapping .heading3}

The following table identifies the mapping used when converting from
native geometry types to GDO geometry types.

+-----------------------+-----------------------+----------------------------+
| Native Geometry Type  | Native Meaning        | GDO Geometry Type          |
+-----------------------+-----------------------+----------------------------+
| Line                  | Line                  | PolylineGeometry           |
+-----------------------+-----------------------+----------------------------+
| Light weight Polyline | Simplified polyline   | CompositePolylineGeometry/ |
|                       | with constant width,  |                            |
|                       | linetype, and so      | CompositePolygonGeometry/  |
|                       | forth. It is          |                            |
|                       | supported in AutoCAD  | PolylineGeometry/          |
|                       | versions 14 and       |                            |
|                       | higher.               | PolygonGeometry            |
|                       |                       |                            |
|                       |                       | In case of bulges a        |
|                       |                       | CompositePolygonGeometry   |
|                       |                       | or                         |
|                       |                       | CompositePolylineGeometry  |
|                       |                       | blob is created depending  |
|                       |                       | upon whether the entity is |
|                       |                       | closed or not.             |
|                       |                       |                            |
|                       |                       | In case of no bulges a     |
|                       |                       | PolygonGeometry/Polyline-  |
|                       |                       | Geometry blob is created   |
|                       |                       | depending upon whether the |
|                       |                       | entity is closed or not.   |
+-----------------------+-----------------------+----------------------------+
| Text                  | Single line of text   | TextPointGeometry          |
|                       |                       |                            |
|                       |                       | The text may be served up  |
|                       |                       | in rich text format, based |
|                       |                       | on the *.ini* file         |
|                       |                       | options.                   |
+-----------------------+-----------------------+----------------------------+
| Point                 | Point                 | OrientedPointGeometry      |
+-----------------------+-----------------------+----------------------------+
| Shape                 | Shape (from           | Not supported              |
|                       | shapefile)            |                            |
+-----------------------+-----------------------+----------------------------+
| Circle                | Circle                | PolygonGeometry            |
+-----------------------+-----------------------+----------------------------+
| Ellipse               | Elliptical Arc /      | PolylineGeometry /         |
|                       | Ellipse               | PolygonGeometry            |
+-----------------------+-----------------------+----------------------------+
| Trace                 | A solid filled path   | PolygonGeometry            |
+-----------------------+-----------------------+----------------------------+
| Solid                 | A filled region       | PolygonGeometry            |
+-----------------------+-----------------------+----------------------------+
| Insert                | AutoCAD Block         | OrientedPointGeometry/     |
|                       |                       | TextPointGeometry/         |
|                       |                       | GeometryCollection.        |
|                       |                       |                            |
|                       |                       | This is served based on    |
|                       |                       | the *.ini* file variables  |
+-----------------------+-----------------------+----------------------------+
| Spline, Dimension,    |                       | Not supported (as these    |
| Ray, Xline,           |                       | are not GIS geometry       |
| Tolerance, Viewport   |                       | types)                     |
+-----------------------+-----------------------+----------------------------+
| Leader line           | A leader is a         | PolylineGeometry           |
|                       | sequence of line      |                            |
|                       | segments with an      |                            |
|                       | arrowhead at one end  |                            |
|                       | and, typically, text  |                            |
|                       | at the other.         |                            |
+-----------------------+-----------------------+----------------------------+
| Face3D                | Face3D is a 3D planar | PolygonGeometry            |
|                       | region bounded by     |                            |
|                       | four points           |                            |
+-----------------------+-----------------------+----------------------------+
| Multiline text        | Multi-line text is a  | TextPointGeometry          |
|                       | long text entity      |                            |
|                       | which can extend onto | The text may be served up  |
|                       | multiple lines        | in rich text format, based |
|                       |                       | on the *.ini* file         |
|                       |                       | options.                   |
+-----------------------+-----------------------+----------------------------+
| Multiline             | Collection of lines   | GeometryCollection         |
+-----------------------+-----------------------+----------------------------+
| Arc                   | Circular arc          | ArcGeometry                |
+-----------------------+-----------------------+----------------------------+
| ProxyData             | Includes lightweight  | CompositePolylineGeometry  |
|                       | polylines, generic    |                            |
|                       | proxy data, and       |                            |
|                       | irregular types such  |                            |
|                       | as ole2, hatch, and   |                            |
|                       | entity. Only          |                            |
|                       | lightweight polylines |                            |
|                       | and generic proxy     |                            |
|                       | data are handled.     |                            |
+-----------------------+-----------------------+----------------------------+
| AttDef                | Text related to       | TextPointGeometry          |
|                       | blocks.               |                            |
+-----------------------+-----------------------+----------------------------+
| TAG                   | Attributes that are   | TextPointGeometry          |
|                       | attached to the block |                            |
|                       | entities in the       |                            |
|                       | drawing file.         |                            |
+-----------------------+-----------------------+----------------------------+
| Solid3D, Region, Body | All these three       | Not supported              |
|                       | elements are stored   |                            |
|                       | in a similar way in   |                            |
|                       | AutoCAD. One of the   |                            |
|                       | following entities    |                            |
|                       | can be part of them:  |                            |
|                       | Box, Cone, Cylinder,  |                            |
|                       | EllipticalCone,       |                            |
|                       | EllipticalCylinder,   |                            |
|                       | Extruded Solid,       |                            |
|                       | Revolved Solid,       |                            |
|                       | Sphere, Torus or      |                            |
|                       | Wedge                 |                            |
+-----------------------+-----------------------+----------------------------+
| Rtext                 | Rich Text Object --   | TextPointGeometry          |
|                       | new entity in AutoCAD |                            |
|                       | R2000                 | The text may be served up  |
|                       |                       | in rich text format, based |
|                       |                       | on the *.ini* file         |
|                       |                       | options.                   |
+-----------------------+-----------------------+----------------------------+
| ARCALIGNEDTEXT        | Text which is aligned | GeometryCollection of      |
|                       | along a given arc \-- | TextPointGeometry          |
|                       | new entity in AutoCAD |                            |
|                       | R2000                 | The text may be served up  |
|                       |                       | in rich text format, based |
|                       |                       | on the *.ini* file         |
|                       |                       | options.                   |
+-----------------------+-----------------------+----------------------------+
| WIPEOUT               | An image entity       | Not Supported              |
|                       | having a background   |                            |
|                       | color \-- new entity  |                            |
|                       | in AutoCAD R2000      |                            |
+-----------------------+-----------------------+----------------------------+
| DIMASSOC              | New Object Type in    | Not Supported              |
|                       | AutoCAD 2002. This    |                            |
|                       | object is associated  |                            |
|                       | with the              |                            |
|                       | \"dimension\" data    |                            |
|                       | type with properties  |                            |
|                       | like snap type, snap  |                            |
|                       | point, rotated        |                            |
|                       | dimension type.       |                            |
+-----------------------+-----------------------+----------------------------+

#### Serving text: {#serving-text .heading4}

Based on the *.ini* file variables, the text entities (text, multiline
text, Rtext, and ArcAlignedText) will be served in rich text format with
the color, size, and font details read from the drawing file. The
mapping of the font, size, and color details are explained below:

- **Font:** If the text is in true type font, the same font name (as
  stored with the text entity) is used along with other formatting
  details like bold, italic, and underline while serving the text in
  rich text format.
- If the text is in AutoCAD's SHX font, the font name is mapped to the
  RTF font name based on the *.ini* file settings. The mapped font name
  is served in the rich text syntax along with the actual text. If no
  matching font is found, Arial is used as the default.
- **Size:** The text height of the text entity will be mapped to the
  font size of the rich text using the font scaling factor defined in
  the *.ini* file. If no scaling factor is defined in the *.ini* file,
  the default font scaling factor of 10 is used to calculate the font
  size.
- **Color:** The ACI (AutoCAD Color Index) value stored with the text
  entity is mapped to the RGB color as per AutoCAD's color table.

**AttDef** and **TAG** entities do not have the font information and
hence will be served up as plain text always.

### Limitations and Issues {#limitations-and-issues .heading3}

The following are the limitations of the AutoCAD scanner:

- Multiple linkages and multiple databases are not supported in this
  version.
- Linetype definitions are found in a *.lin* file, which is an ASCII
  file format that is delivered with the AutoCAD product, and the
  linetype definitions become part of the drawing file when loaded in
  AutoCAD. The linetype definition is just a replica of the linetype
  pattern defined in the AutoCAD product-delivered *.lin* files. The
  definition specifies the minimum dash length and gap length for a
  particular pattern. When a linetype is applied to a linear geometry in
  the AutoCAD product, the gap lengths are retained as is. The dashes
  that appear in the middle of line geometry are also retained as is,
  but the dash lengths at the beginning and end of line geometry are
  adjusted as needed. Because GeoMedia client is not aware of adjusting
  the dash lengths, the style pattern appears slightly different in
  AutoCAD and GeoMedia.
- Complex linetypes (linetypes with embedded text and shapes) like
  Fencelines, Railway lines, and ZigZag, etc., are not supported for
  CustomSequence GField. These are instead mapped to Solid line style.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [CAD Server Schema](cadserverschema.htm){target="_self"}              |
|                                                                       |
| [IGDS Scanner](igdsscanner.htm){target="_self"}                       |
|                                                                       |
| [MicroStation Version 8                                               |
| Scanner](microstationversion8scanner.htm){target="_self"}             |
|                                                                       |
| [Error Handling](errorhandling.htm){target="_self"}                   |
|                                                                       |
| [Rich Text Format (RTF) Specification](rtfspec.htm){target="_self"}   |
+-----------------------------------------------------------------------+
