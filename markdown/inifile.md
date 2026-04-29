### .INI File {#t121464 .heading3}

### AutoCAD Scanner {#autocad-scanner .heading3}

The *.ini* file has to be specified in the *.csd* file. This section
explains the variables that can be used in the *.ini* file to specify
the behavior of the CAD-AutoCAD server.

#### For serving blocks: {#for-serving-blocks .heading4}

An AutoCAD \"block\" can be composed of many types of subordinate
elements. An AutoCAD block is manifest in an AutoCAD *.dwg* file through
an \"insert\". Each insert has its own location, rotation, scaling, and
so forth. Each of the constituent entities within the block can be from
a different layer, with its own set of graphic properties while the
block itself can be in a different layer. The block entity is served
based on the *.ini* file variables. Any one or more of the following
*.ini* file settings may be used:

- **SERVE BLOCK ORIGIN:TRUE/FALSE** -- do or do not serve the block's
  origin as an OrientedPointGeometry in a field of type/subtype
  gdbSpatial/gdbPoint. The default value is **TRUE**.
- **SERVE BLOCK GEOMETRY:TRUE/FALSE/EXPLODE** -- If the value is set to
  TRUE, the data server serves the block's spatial components as a
  GeometryCollection in a field of type/subtype
  gdbSpatial/gdbAnySpatial. If the value is set to FALSE, the block's
  spatial components are not served. The default value is **FALSE**. If
  this option is **TRUE**, but a particular block does not contain
  geometry, then a NULL geometry is served for that block.
- If the value is set to **EXPLODE**, the data server processes each of
  the block's spatial components as separate entities. Thus, the data
  server will generate different records for a block entity, with the
  graphic properties of the constituent components. The feature class
  criteria are applied on each of the spatial components individually.
- For example, suppose that a particular block has three polyline
  entities. When this .ini variable is set to TRUE, the data server will
  serve the block as a collection of the polyline geometries with the
  graphic properties of the block. When the .ini variable is set to
  FALSE, the data server will not serve the geometry -- a NULL geometry
  is served with the graphic properties of the block. When this .ini
  variable is set to EXPLODE, the data server will serve three different
  records for each of the polyline entity with the graphic properties of
  the respective components.
- **SERVE BLOCK TEXT:TRUE/FALSE/EXPLODE** -- If the value is set to
  TRUE, the data server serves the block's text components as a
  GeometryCollection in a field of type/subtype
  gdbGraphic/gdbGraphicsText. If the value is set to FALSE, the block's
  text components are not served. The default value is **FALSE**. If
  this option is **TRUE**, but a particular block does not contain text,
  then a NULL geometry is served for that block.
- If the value is set to **EXPLODE**, the data server processes the
  block's text components as separate entities. Thus, the data server
  will generate different records for a block entity, with the graphic
  properties of the respective text components. The feature class
  criteria are applied on each of the text components individually. For
  example, suppose that a particular block has three text components
  with the text strings \"text1\", \"text2\", \"text3\". When this
  *.ini* variable is set to TRUE, the data server will serve this as a
  collection of text geometries with the graphic properties of the
  block. When the *.ini* variable is set to FALSE, the data server will
  not serve the geometry -- a NULL geometry is served with the graphic
  properties of the block. When this *.ini* variable is set to EXPLODE,
  the data server will serve three different records for each of the
  text components with the graphic properties of the respective text
  components. In the *.csd* file, the fields must be defined with the
  appropriate geometry types/subtypes, for receiving the various block
  data. If the user requests the origin without providing a Point field,
  requests the geometry without providing an AnySpatial field, or
  requests the text without providing a GraphicsText field, then the
  *.ini* file variables will be ignored.

#### For serving text: {#for-serving-text .heading4}

The following *.ini* file variables help the user in specifying the font
details to serve the text (stored in AutoCAD SHX fonts) in rich text
format.

- **SERVE RICH TEXT: TRUE/FALSE:** The user can specify that all the
  text be served as rich text with this *.ini* variable. The default
  value of this variable, in the absence of the text font related *.ini*
  variables (**SERVE RICH TEXT** and **FONT NAME**), is FALSE. The user
  will ignore the LegendEntry extension served by the data server for
  the text features populated in rich text format if SERVE RICH TEXT is
  set to TRUE.
- **FONT NAME \<xyz\> =** This *.ini* file variable is used to map the
  AutoCAD SHX font name to the font name of rich text format, along with
  the font pitch, font family, character set, bold and italic qualifiers
  and the scaling factor for the corresponding font. This helps in
  serving the text in user specified font. The user can specify the font
  scaling factor (with the fscale: identifier) to be used to map the
  text height to the font size, while serving the text in RTF. This
  value will be multiplied with the text height (in drawing units) and
  rounded off to the nearest integer to get the font size of the RTF
  text. The default value of the font scaling factor, is 10. This value
  is required on a per font basis because the character size might
  differ from font to font. The value specified against the charset:
  identifier specifies the character set of a font in the font table.
  Default value of this identifier is 0. The value specified against the
  pitch: identifier specifies the pitch of the font in the font table.
  The valid values for the pitch identifier are 0 (default pitch),
  1(fixed pitch) and 2 (variable pitch). The default value of this
  identifier is 0. The value specified against the family: identifier
  specifies the family of the font in the font table. The valid values
  are nil, roman, swiss, modern, script, decor, tech, bidi. The default
  value of this identifier is \"nil\". Refer to the [Rich Text (RTF)
  Format
  Specification](rtfspec.htm "Rich Text Format (RTF) Specification"){#h121465
  .jumptemplate target="_self"} section for more details on font pitch,
  font family and charset.
- You must mention the mapping for all the SHX fonts used in the drawing
  file. For true type fonts, the scaling factor alone has to be
  specified. The syntax is as follows: FONT NAME \<name1\> = \<font
  name1\>\[,b\]\[,i\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
  swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\] FONT
  NAME \<name2\> = \<font
  name2\>\[,b\]\[,i\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
  swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\] DEFAULT
  FONT = \<font
  name3\>\[,b\]\[,i\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
  swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\] The
  keyword **DEFAULT FONT** allows all the text elements (other than
  those mapped explicitly in the *.ini* file) to be displayed in the
  font as specified against the keyword **DEFAULT FONT**. **Example:**
  FONT NAME RomanT.SHX = Times New Roman,b,fscale:50 FONT NAME
  Italic.SHX = Arial,I FONT NAME Times New Roman = Times New
  Roman,fscale:50 DEFAULT FONT = Courier New,b,fscale:8 In the above
  example, the AutoCAD SHX font \"RomanT\" will be mapped to \"Times New
  Roman\" font and text will be bold and the font size of the text will
  be 50 times the text height in drawing units -- this means that if the
  AutoCAD text entity had a text height of 0.2 drawing units, the RTF
  text will be served with a font size of 10. In the above example,
  AutoCAD SHX font \"Italic\" will be mapped to \"Arial\" font with a
  font scaling of 10, which is the default font scale factor and a font
  scaling factor of 50 will be applied to the TrueType font \"Times New
  Roman\". The font names specified in the *.ini* file will not be
  validated. If the client does not recognize the font name for a
  particular text element, then the display font for that text element
  will be according to the client's behavior. In the absence of the font
  mapping keyword in the *.ini* file, or in the absence of a mapping for
  a particular font name and the DEFAULT FONT, the default font of Arial
  will be used. The font mapping specified in the *.ini* file is ignored
  if the *.ini* variable **SERVE RICH TEXT:** is set to FALSE.

#### MAXIMUM NUMBER OF FILES OPEN keyword: {#maximum-number-of-files-open-keyword .heading4}

By design, AutoCAD Scanner scans all drawing files in a dataset to
determine if the elements within each drawing file match the criteria
specified for the feature class definition. The scanner subsequently
reads only the matching elements to serve the necessary attributes and
geometry. Opening and closing the drawing file for each process stage is
costly and can result in poor performance; however, keeping all the
drawing files open might lead to excessive memory consumption,
especially in cases where the dataset contains many drawing files. As a
result, the data server, by default, keeps only a maximum of 100 drawing
files concurrently open. This usually provides a good balance between
application memory consumption and performance. For dataset cases where
this default number of concurrently open files is not optimal, the
keyword "MAXIMUM NUMBER OF FILES OPEN" can be set to a more appropriate
number for the given dataset. The default value is 100.

Usage: MAXIMUM NUMBER OF FILES OPEN: 10

### IGDS Scanner {#igds-scanner .heading3}

The *.ini* file has to be specified in the *.csd* file.  This section
explains the variables that can be used in the *.ini* file to specify
the behavior of the CAD-IGDS server.

#### For serving cells: {#for-serving-cells .heading4}

If the cell is an orphan cell, the cell components will be served as a
BoundaryGeometry in a field of type/subtype gdbSpatial/gdbAreal. For all
other circumstances, the cell is served based on the *.ini* variables. 
Any one or more of the following *.ini* file settings may be used.

- **SERVE CELL ORIGIN:TRUE/FALSE** -- do or do not serve the cell's
  origin as an OrientedPointGeometry in a field of type/subtype
  gdbSpatial/gdbPoint.  The default value is TRUE.
- **SERVE CELL GEOMETRY:TRUE/FALSE** -- do or do not serve the cell's
  spatial components as a GeometryCollection in a field of type/subtype
  gdbSpatial/gdbAnySpatial.  The default value is FALSE.  If this option
  is TRUE, but a particular cell does not contain geometry or contains
  any unsupported elements, then a NULL geometry is served for that
  cell.
- **SERVE CELL TEXT:TRUE/FALSE** -- do or do not serve the cell's text
  components as a GeometryCollection in a field of type/subtype
  gdbGraphic/gdbGraphicsText. The default value is FALSE. If this option
  is TRUE, but a particular cell does not contain text, then a NULL
  geometry is served for that cell.

The above *.ini* options are not mutually exclusive. In the *.csd* file,
the fields must be defined with the appropriate geometry types/subtypes,
for receiving the various cell data.  If the user requests the origin
without providing a Point field, requests the geometry without providing
an AnySpatial field, or requests the text without providing a
GraphicsText field, then the *.ini* file variables will be ignored.

#### For text justification: {#for-text-justification .heading4}

By default the \"Justification\" characteristic of IGDS text is
faithfully carried through to the "Alignment" property of each
corresponding TextPointGeometry.

IGDS text is always stored with a lower left origin.  Therefore, in
order to correctly position each TextPointGeometry, the data server by
default calculates its origin by starting with the IGDS text origin and
adding either half (for Center) or all (for Right/Upper) of the text
width or height, according to the Justification setting.

Unfortunately, the exact text width and height of IGDS text cannot be
accurately determined, so in many instances in which you have center or
right/top justified text, the TextPointGeometry appears to be in the
wrong location. The following *.ini* variables can be used to eliminate
the text positioning errors.

- **FORCE TEXT JUSTIFICATION: LOWERLEFT / CENTERLEFT / UPPERLEFT:** You
  can serve all of your text left- justified using this *.ini* variable.
  This *.ini* variable sets the alignment of each output
  TextPointGeometry to the designated setting, minimizing or eliminating
  text positioning errors.  By default, in the absence of this *.ini*
  variable, each IGDS text element is served with its actual
  justification.
- While use of this *.ini* variable does not preserve the original
  justification of the IGDS text, it does correctly position the text,
  assuming that the user chooses a TrueType font for his TextStyle which
  maps well to the font used in MicroStation.
- The provision of LowerLeft alignment would yield the only truly
  accurate origin. The provision of CenterLeft and UpperLeft options is
  to accommodate another idiosyncrasy of IGDS text handling,
  specifically that MicroStation font heights are measured from baseline
  to ascender, while Microsoft font heights are measured from descender
  to ascender. Provision of these three options offers the user the
  flexibility needed to get the most accurate text positioning.
- **TEXT ORIGIN BY RANGE: TRUE/FALSE :** The text origin is calculated
  based on the element range using this *.ini* variable. Setting this
  variable preserves the actual alignment of each output
  TextPointGeometry while calculating the position from the text element
  range.  By default, in the absence of this *.ini* variable, each IGDS
  text element is served with its position calculated from the origin. 
  If the *.ini* variable **FORCE TEXT JUSTIFICATION** is present, it
  overrides the *.ini* variable **TEXT ORIGIN BY RANGE**.  The default
  behavior in the absence of this *.ini* variable is FALSE.
- If this variable is set to TRUE, the text origin is calculated based
  on the element range (xlo, xhi, etc.) and that position is returned as
  the origin of the TextPointGeometry, with the proper alignment.

#### For Text font: {#for-text-font .heading4}

The following *.ini* variables help you in specifying the font details
to serve the text in rich text format.

- **SERVE RICH TEXT: TRUE/FALSE:** The user can specify that all the
  text be served as rich text with this *.ini* variable. The default
  value of this variable, in the absence of the text font related *.ini*
  variables (**SERVE RICH TEXT** and **FONT MAPPING**), is FALSE. The
  user will ignore the LegendEntry extension served by the data server
  for the text features populated in rich text format if SERVE RICH TEXT
  is set to TRUE.
- **FONT NUMBER \<xyz\> =** This *.ini* variable is used to map the
  MicroStation font number to the font name of rich text format, along
  with the font pitch, font family, character set, bold, underline,
  italic qualifiers and the scaling factor for the corresponding font.
  This helps in serving the text in a user-specified font. IGDS text
  element has the font information as the font number, which is again
  mapped to the font name, using an external font resource file. You can
  specify the font scaling factor (with the fscale: identifier) to be
  used to map the text height to the font size, while serving the text
  in RTF. This value will be multiplied with the text height (in decimal
  master design file units) and rounded off to the nearest integer to
  get the font size of the RTF text. The default value of the font
  scaling factor, is 0.1. This value, in terms of decimal master design
  file units, is required on a per font basis because the character size
  differs from font to font. The default value is 0.1. The value
  specified against the charset: identifier specifies the character set
  of a font in the font table. Default value of this identifier is 0.
  The value specified against the pitch: identifier specifies the pitch
  of the font in the font table. The valid values for the pitch
  identifier are 0 (default pitch), 1(fixed pitch) and 2 (variable
  pitch). The default value of this identifier is 0. The value specified
  against the family: identifier specifies the family of the font in the
  font table. The valid values are nil, roman, swiss, modern, script,
  decor, tech, bidi. The default value of this identifier is "nil". 
  Refer to the [Rich Text Format (RTF)
  Specification](rtfspec.htm "Rich Text Format (RTF) Specification"){#h121465_2
  .jumptemplate target="_self"} section for more details on font pitch,
  font family and charset.

You must mention the mapping for all the font numbers used in the design
file. The syntax is as follows:

`FONT NUMBER <font number1> = <fontname1>[,b][,i][,u][,fscale:<value>][,pitch:<0/1/2>][,family:<nil/roman/ swiss/modern/script/decor/tech/bidi>][,charset:<value>]`{.monospace}

`FONT NUMBER <font number2>= <font name2>[,b][,i][,u][,fscale:<value>][,pitch:<0/1/2>][,family:<nil/roman/ swiss/modern/script/decor/tech/bidi>][,charset:<value>]`{.monospace}

`DEFAULT FONT = <font name3>[,b][,i][,u][,fscale:<value>][,pitch:<0/1/2>][,family:<nil/roman/ swiss/modern/script/decor/tech/bidi>][,charset:<value>]`{.monospace}

The keyword **DEFAULT FONT** allows all the text elements (other than
those mapped explicitly in the *.ini* file) to be displayed in the font
as specified against the keyword **DEFAULT FONT**.

**Example:**

`FONT NUMBER 1 = Arial,ul,fscale:7`{.monospace}

`FONT NUMBER 2 = Times New Roman,b,i,ul,fscale:10`{.monospace}

`FONT NUMBER 3 = Times New Roman`{.monospace}

`DEFAULT FONT = Courier New,b,fscale:8`{.monospace}

In the above example, the MicroStation font number 1 will be mapped to
"Arial" font and text will be underlined and the font size of the text
will be 7 times the text height in decimal master design file units --
this means that if the MicroStation text element had a text height of 2
decimal master design file units, the RTF text will be served with a
font size of 14. In the above example, MicroStation font number 3 will
be mapped to "Times New Roman" font with a font scaling of 0.1, which is
the default font scale factor.

The font names specified in the *.ini* file will not be validated. If
the client does not recognize the font name for a particular text
element, then the display font for that text element will be according
to the client's behavior.

In the absence of the font mapping keyword in the *.ini* file, or in the
absence of a mapping for a particular font number and the **DEFAULT
FONT**, the default font of Arial will be used.

The font mapping specified in the *.ini* file is ignored if the *.ini*
variable **SERVE RICH TEXT:** is set to FALSE.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can display MicroStation text
as Rich Text Format (RTF) in the GeoWorkspace. This can be accomplished
by using **SERVE RICH TEXT:** TRUE in the warehouse configuration file
(*.ini*) defined for the CAD connection. The Define Warehouse
Configuration Utility can be used to create the *.ini* file. Once
created, edit the CAD Schema Definition (*.csd*) file and use **Options
\> Connection** to select the *.ini* file for the **Warehouse
configuration file**.

RTF text embeds the text characteristics into the geometry of the
record, so if you import the data into a read/write warehouse you can
use the **Edit \> Text** command to review/edit the characteristics.
Serving text as RTF text is useful for situations where you have
multiple text sizes within the same feature class. For example, if you
have city names text each piece of MicroStation text can have different
font characteristics. If your text has basically the same sizes and font
within any one feature class then serving RTF may not be required. Use
of GeoMedia Style Definitions would be good in such cases for defining
the default text characteristics.

When serving text as RTF you should also map the MicroStation fonts to
Windows True Type fonts declaring **FONT NUMBER** and/or **DEFAULT
FONT** mappings in the *.ini* file. These mappings allow you to
essentially match MicroStation fonts to the desired windows font and
font characteristics (for example, bold, italic, etc.). More
importantly, they also allow you to set the font scaling (fscale)
factor.

**Example from a warehouse configuration (.ini) file:**

SERVE RICH TEXT:TRUE

FONT NUMBER 59 = MONOTYPE CORSIVA,i,b,u,fscale:0.05

DEFAULT FONT =Times New Roman,b,fscale:.07

Note that font mappings using either **FONT NUMBER** and/or **DEFAULT
FONT** are ignored if **SERVE RICH TEXT** is not set to TRUE.

In the above example, the CAD text will be served as RTF text into
GeoMedia. If the CAD text is font 59 then it will be displayed in
GeoMedia as:

Monotype Corsiva font, italic, bold, and underlined. The size of the
text in GeoMedia will be a point size derived from the fscale value
(0.05 in this case) where the Point Size = (fscale value)\*(MicroStation
Master Unit Text Height).

So if font 59 text was 147 feet (master units) high in the MicroStation
CAD file. Then the resultant point size in GeoMedia would be 0.05 \*
147=7.35. Since text point sizes must map to integer values, the
resultant pt size in GeoMedia would be 7.

If any other font is found besides font 59, then the Default Font will
be used, in our example: Times New Roman, Bold with a scaling factor of
0.07.

#### For grouping the elements with the same graphic group number: {#for-grouping-the-elements-with-the-same-graphic-group-number .heading4}

Graphic groups are the most flexible grouping technique in MicroStation.
However, each of the elements can have different graphic properties.
When a text is placed in MicroStation "along element", each letter of
the text string is placed as an independent text (Type 17) element with
the same graphic group number assigned to each of the text elements. The
ExportToDesignFileService object also uses this concept to export the
elements with the same graphic group number to indicate the "grouping",
if the GraphicGroup property of the export service is not set. For
example, a Collection geometry will be exported as multiple IGDS
elements with the same graphic group number assigned to each of them.
The following *.ini* variables are used by the data server to serve the
IGDS elements with the same graphic group number as a collection.

- **GROUP TEXT BY GRAPHIC GROUP: TRUE/FALSE:** You can group all of your
  text with the same graphic group number as a single record, using this
  *.ini* variable. When this variable is set to TRUE, the data server
  will serve all the grouped text elements as a collection. Only the
  elements with the same graphic group number in a single design file
  are grouped. The graphic properties and attribute linkages of the
  first text element will be considered for populating the respective
  GFields. However the \"GraphicTextString\" and
  \"GraphicTextStringMemo\" attributes are populated from the text
  strings of all the text elements that form the collection, separated
  by a delimiter (as specified by the **GRAPHICTEXTSTRING DELIMITER**
  *.ini* keyword). By default, in the absence of this *.ini* variable,
  each IGDS text element is served as a different record.
- **GROUP GEOMETRY BY GRAPHIC GROUP: TRUE/FALSE:** You can group all of
  his elements with the same graphic group number as a single record,
  using this *.ini* variable. When this variable is set to TRUE, the
  data server will serve all the grouped elements as a collection
  geometry. Only the elements with the same graphic group number in a
  single design file are grouped.  Note that irrespective of this *.ini*
  variable, a boundary geometry will always be created from the
  consecutive IGDS elements if the first one is solid and complex and
  the following are complex with hole flag set.
- The graphic properties and attribute linkages of the first element
  will be considered for populating the respective GFields. By default,
  in the absence of this *.ini* variable, each IGDS element is served as
  a different record.
- **GRAPHICTEXTSTRING DELIMITER:** The IGDS scanner serves the text
  string of either a Type 7 or a Type 17 text element in the
  "GraphicTextString" attribute and "GraphicTextStringMemo" attributes.
  For Type 17 text element, this attribute is served with the text
  string and for Type 17 text node element, this attribute is served by
  concatenating all the text strings from the corresponding text
  elements. The delimiter to be used to concatenate these text elements
  can be specified using the INI variable "GRAPHICTEXTSTRING DELIMITER".
  Default value is semicolon - ";".

**Example:** GRAPHICTEXTSTRING DELIMITER: \$

### MicroStation V8 Scanner {#microstation-v8-scanner .heading3}

The *.ini* file has to be specified in the *.csd* file. This section
explains the variables that can be used in the *.ini* file to specify
the behavior of the CAD-MicroStation V8 server.

#### For serving named and shared cells: {#for-serving-named-and-shared-cells .heading4}

The cell is served based on the *.ini* variables. Any one or more of the
following *.ini* file settings may be used:

- **SERVE CELL ORIGIN:TRUE/FALSE** -- Do or do not serve the cell's
  origin as an OrientedPointGeometry in a field of type/subtype
  gdbSpatial/gdbPoint. The default value is **TRUE**.
- **SERVE CELL GEOMETRY:TRUE/FALSE/EXPLODE** -- If the value is set to
  **TRUE**, the data server serves the cell's spatial components as a
  GeometryCollection in a field of type/subtype
  gdbSpatial/gdbAnySpatial. If the value is set to **FALSE**, the
  cell\'s spatial components are not served. The default value is
  **FALSE**. If this option is **TRUE**, but a particular cell does not
  contain geometry, then a NULL geometry is served for that cell.
- If the value is set to **EXPLODE**, the data server processes each of
  the cell's spatial components as separate graphic elements. Thus, the
  data server will generate a separate record for each graphic element
  in the cell, with the properties of the respective components. The
  feature class criteria are applied on each of the spatial components
  individually.
  - For example, if a particular cell has three polyline elements, when
    this INI variable is set to **TRUE**, the data server will serve the
    cell as a collection of the polyline geometries with the properties
    of the cell. When the INI variable is set to **FALSE**, the data
    server will not serve the geometry -- a NULL geometry is served with
    the properties of the cell. When this INI variable is set to
    **EXPLODE**, the data server will serve one record for each of the
    three polyline elements with the properties of the respective
    components.
- **SERVE CELL TEXT:TRUE/FALSE** -- Do or do not serve the cell's text
  components as a GeometryCollection in a field of type/subtype
  gdbGraphic/gdbGraphicsText. The default value is **FALSE**. If this
  option is **TRUE**, but a particular cell does not contain text, then
  a NULL geometry is served for that cell.

In the *.csd* file, the fields must be defined with the appropriate
geometry types/subtypes for receiving the various cell data. If the user
requests the origin without providing a Point field, requests the
geometry without providing an AnySpatial field, or requests the text
without providing a GraphicsText field, then the *.ini* file variables
will be ignored.

An orphan cell is served as BoundaryGeometry, irrespective of the above
*.ini* variables.

#### For grouping the elements with the same graphic group number: {#for-grouping-the-elements-with-the-same-graphic-group-number-1 .heading4}

Graphic groups are the most flexible grouping technique in MicroStation.
However, each of the elements can have different graphic properties.
When text is placed in MicroStation "along element", each letter of the
text string is placed as an independent text (Type 17) element with the
same graphic group number assigned to each of the text elements. The
ExportToMstnV8Service object also uses this concept to export the
elements with the same graphic group number to indicate the "grouping",
if the GraphicGroup property of the export service is not set. For
example, a Collection geometry will be exported as multiple *.dgn*
elements with the same graphic group number assigned to each of them.
The following *.ini* variables are used by the data server to serve the
*.dgn* file elements with the same graphic group number as a collection.

- **GROUP TEXT BY GRAPHIC GROUP: TRUE/FALSE:** You can group all of your
  text with the same graphic group number as a single record using this
  *.ini* variable. When this variable is set to TRUE, the data server
  will serve all the grouped text elements as a collection. Only the
  elements with the same graphic group number in a single design file
  are grouped. The graphic properties of the first text element will be
  considered for populating the respective GFields. However, the
  \"GraphicTextString\" and \"GraphicTextStringMemo\" attributes are
  populated from the text strings of all the text elements that form the
  collection, separated by a delimiter (as specified by the
  **GRAPHICTEXTSTRING DELIMITER** *.ini* keyword). By default, in the
  absence of this *.ini* variable, each text element is served as a
  different record.

- **GROUP GEOMETRY BY GRAPHIC GROUP: TRUE/FALSE:** You can group all of
  your elements with the same graphic group number as a single record
  using this *.ini* variable. When this variable is set to TRUE, the
  data server will serve all the grouped elements as a collection
  geometry. Only the elements with the same graphic group number in a
  single design file are grouped. Note that irrespective of this *.ini*
  variable, a boundary geometry will always be created from the
  consecutive elements if the first one is solid and complex and the
  following are complex with hole flag set. The graphic properties of
  the first element will be considered for populating the respective
  GFields. By default, in the absence of this *.ini* variable, each
  element is served as a different record.

- **GRAPHICTEXTSTRING DELIMITER:** The MicroStation V8 scanner serves
  the text string of either a Type 7 or a Type 17 text element in the
  "GraphicTextString" attribute and "GraphicTextStringMemo" attributes.
  For Type 17 text element, this attribute is served with the text
  string; and for Type 17 text node element, this attribute is served by
  concatenating all the text strings from the corresponding text
  elements. The delimiter to be used to concatenate these text elements
  can be specified using the INI variable "GRAPHICTEXTSTRING DELIMITER".
  The default value is semicolon - ";".

  **Example:** GRAPHICTEXTSTRING DELIMITER: \$

#### For serving TextNode as multiline test: {#for-serving-textnode-as-multiline-test .heading4}

- **SERVEVE TEXTNODE AS MULTILINE TEXT keyword**: By default,
  MicroStation V8 scanner serves Text Node as text geometry collection.
  If the INI variable "SERVE TEXTNODE AS MULTILINE TEXT" is set to TRUE,
  Text Node is served as multi-line text geometry. The default value is
  FALSE. For text along element (which is a text node), this INI keyword
  will be ignored, i.e., the scanner always serves it as a composite
  text collection.

#### For maximum number of files open: {#for-maximum-number-of-files-open .heading4}

- **MAXIMUM NUMBER OF FILES OPEN keyword:** By design, MicroStation V8
  scanner scans all design files in a dataset to determine if the
  elements within each design file match the criteria specified for the
  feature class definition. The scanner subsequently reads only the
  matching elements to serve the necessary attributes and geometry.
  Opening and closing the design file for each process stage is costly
  and can result in poor performance; however, keeping all the design
  files open might lead to excessive memory consumption, especially in
  cases where the dataset contains many design files. As a result, the
  dataserver, by default, keeps only a maximum of 100 design files
  concurrently open. This usually provides a good balance between
  application memory consumption and performance. For dataset cases
  where this default number of concurrently open files is not optimal,
  the keyword "MAXIMUM NUMBER OF FILES OPEN" can be set to a more
  appropriate number for the given dataset. The default value is 100.

  Example Usage: MAXIMUM NUMBER OF FILES OPEN: 10

#### For text justification: {#for-text-justification-1 .heading4}

By default the \"Justification\" characteristic of  the text element is
faithfully carried through to the "Alignment" property of each
corresponding TextPointGeometry.

MicroStation stores text with a lower left origin.  Therefore, in order
to correctly position each TextPointGeometry, the data server by default
calculates its origin by starting with the origin of the text element
and adding either half (for Center) or all (for Right/Upper) of the text
width or height, according to the Justification setting.

Unfortunately, the exact text width and height of the text element
cannot be accurately determined, so in many instances in which you have
center or right/top justified text, the TextPointGeometry appears to be
in the wrong location. The following *.ini* variables can be used to
eliminate the text positioning errors but does not affect the
GraphicTextJustification attribute value.

- **FORCE TEXT JUSTIFICATION: LOWERLEFT / CENTERLEFT / UPPERLEFT:** You
  can serve all of your text left- justified using this *.ini* variable.
  This *.ini* variable sets the alignment of each output
  TextPointGeometry to the designated setting, minimizing or eliminating
  text positioning errors.  By default, in the absence of this *.ini*
  variable, each text element is served with its actual justification.
- While use of this *.ini* variable does not preserve the original
  justification of the text element, it does correctly position the
  text, assuming that you chose a TrueType font for your TextStyle which
  maps well to the font used in MicroStation.
- The provision of LowerLeft alignment would yield the only truly
  accurate origin. The provision of CenterLeft and UpperLeft options is
  to accommodate another idiosyncrasy of text handling, specifically
  that MicroStation font heights are measured from baseline to ascender,
  while Microsoft font heights are measured from descender to ascender.
  Provision of these three options offers you the flexibility needed to
  get the most accurate text positioning.
- **TEXT ORIGIN BY RANGE: TRUE/FALSE :** The text origin is calculated
  based on the element range using this *.ini* variable. Setting this
  variable preserves the actual alignment of each output
  TextPointGeometry while calculating the position from the text element
  range.  By default, in the absence of this *.ini* variable, each text
  element is served with its position calculated from the origin.  If
  the *.ini* variable **FORCE TEXT JUSTIFICATION** is present, it
  overrides the *.ini* variable **TEXT ORIGIN BY RANGE**.  The default
  behavior in the absence of this *.ini* variable is FALSE.
- If this variable is set to TRUE, the text origin is calculated based
  on the element range (xlo, xhi, etc.) and that position is returned as
  the origin of the TextPointGeometry, with the proper alignment.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} TEXT ORIGIN BY RANGE will usually
provide better results than FORCE TEXT JUSTIFICATION.

#### For Text font: {#for-text-font-1 .heading4}

MicroStation V8 supports TrueType and AutoCAD SHX fonts natively, alone
with the traditional MicroStation fonts stored in the resource file. The
following *.ini* variables help you in specifying the font details to
serve the text in rich text format.

- **SERVE RICH TEXT: TRUE/FALSE:** The you can specify that all the text
  be served as rich text with this *.ini* variable. The default value of
  this variable, in the absence of the text font related *.ini*
  variables (**SERVE RICH TEXT** and **FONT NUMBER/NAME**), is FALSE.
  The user will ignore the LegendEntry extension served by the data
  server for the text features populated in rich text format if SERVE
  RICH TEXT is set to TRUE.
- **FONT NUMBER \<xyz\> =** This *.ini* variable is used to map the
  MicroStation (or AutoCAD SHX) font number to the font name of rich
  text format, along with the font pitch, font family, character set,
  bold qualifier, and the scaling factor for the corresponding font.
  With MicroStation V8, underline and italic qualifiers specified while
  placing text are stored as user data linkages along with the text
  element. As these qualifiers are read from the design file itself, no
  *.ini* variables are required to specify these qualifiers.
- **FONT NAME \<xyz\> =** This *.ini* variable is used to map the
  AutoCAD SHX front name to the font name of rich text format, along
  with the font pitch, font family, character set, bold qualifier and
  the scaling factor for the corresponding font. For a particular
  AutoCAD SHX font, if both the font number and font name mappings are
  specified, the font name mapping will override the font number
  mapping.

For TrueType fonts, the scaling factor alone has to be specified.

The above variables help in serving the text in a user- specified font.
You can specify the font scaling factor (with the fscale: identifier) to
be used to map the text height to the font size, while serving the text
in RTF. This value will be multiplied with the text height (in decimal
master design file units) and rounded off to the nearest integer to get
the font size of the RTF text. The default value of the font scaling
factor, is 0.1. This value, in terms of decimal master design file
units, is required on a per font basis because the character size
differs from font to font. The default value is 0.1. The value specified
against the charset: identifier specifies the character set of a font in
the font table. Default value of this identifier is 0. The value
specified against the pitch: identifier specifies the pitch of the font
in the font table. The valid values for the pitch identifier are 0
(default pitch), 1(fixed pitch) and 2 (variable pitch). The default
value of this identifier is 0. The value specified against the family:
identifier specifies the family of the font in the font table. The valid
values are nil, roman, swiss, modern, script, decor, tech, bidi. The
default value of this identifier is "nil".  Refer to the [Rich Text
Format (RTF)
Specification](rtfspec.htm "Rich Text Format (RTF) Specification"){#h121465_3
.jumptemplate target="_self"} section for more details on font pitch,
font family and charset.

You must mention the mapping for all the font numbers used in the design
file. The syntax is as follows:

`FONT NUMBER <font number1> = <fontname1>[,b][,fscale:<value>][,pitch:<0/1/2>][,family:<nil/roman/ swiss/modern/script/decor/tech/bidi>][,charset:<value>]`{.monospace}

`FONT NUMBER <font number2>= <font name2>[,b][,fscale:<value>][,pitch:<0/1/2>][,family:<nil/roman/ swiss/modern/script/decor/tech/bidi>][,charset:<value>]`{.monospace}

`DEFAULT FONT = <font name3>[,b][,fscale:<value>][,pitch:<0/1/2>][,family:<nil/roman/ swiss/modern/script/decor/tech/bidi>][,charset:<value>]`{.monospace}

The keyword **DEFAULT FONT** allows all the text elements (other than
those mapped explicitly in the *.ini* file) to be displayed in the font
as specified against the keyword **DEFAULT FONT**.

**Example:**

`FONT NUMBER 1 = Arial,fscale:7`{.monospace}

`FONT NUMBER 2 = Times New Roman,b,fscale:10`{.monospace}

`FONT NAME Italic.SHX = Verdana`{.monospace}

`FONT NAME Times New Roman = Times New Roman,fscale:9`{.monospace}

`DEFAULT FONT = Courier New,b,fscale:8`{.monospace}

In the above example, the MicroStation font number 1 will be mapped to
"Arial" font and the font size of the text will be 7 times the text
height in decimal master design file units -- this means that if the
MicroStation text element had a text height of 2 decimal master design
file units, the RTF text will be served with a font size of 14. In the
above example, AutoCAD SHX front \"Italic\" will be mapped to
\"Verdana\" font with a font scaling of 0.1, which is the default font
scale factor. A font scaling factor of 9 will be applied to the TrueType
font \"Times New Roman\".

The font names specified in the *.ini* file will not be validated. If
the client does not recognize the font name for a particular text
element, then the display font for that text element will be according
to the client's behavior.

In the absence of the font mapping keyword in the *.ini* file, or in the
absence of a mapping for a particular font number and the **DEFAULT
FONT**, the default font of Arial will be used.

The font mapping specified in the *.ini* file is ignored if the *.ini*
variable **SERVE RICH TEXT:** is set to FALSE.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can display MicroStation text
as Rich Text Format (RTF) in the GeoWorkspace. This can be accomplished
by using **SERVE RICH TEXT:** TRUE in the warehouse configuration file
(*.ini*) defined for the CAD connection. The Define Warehouse
Configuration Utility can be used to create the *.ini* file. Once
created, edit the CAD Schema Definition (*.csd*) file and use **Options
\> Connection** to select the *.ini* file for the **Warehouse
configuration file**.

RTF text embeds the text characteristics into the geometry of the
record, so if you import the data into a read/write warehouse you can
use the **Edit \> Text** command to review/edit the characteristics.
Serving text as RTF text is useful for situations where you have
multiple text sizes within the same feature class. For example, if you
have city names text each piece of MicroStation text can have different
font characteristics. If your text has basically the same sizes and font
within any one feature class then serving RTF may not be required. Use
of GeoMedia Style Definitions would be good in such cases for defining
the default text characteristics.

When serving text as RTF you should also map the MicroStation fonts to
Windows True Type fonts declaring **FONT NUMBER** and/or **DEFAULT
FONT** mappings in the *.ini* file. These mappings allow you to
essentially match MicroStation fonts to the desired windows font and
font characteristics (for example, bold, italic, etc.). More
importantly, they also allow you to set the font scaling (fscale)
factor.

**Example from a warehouse configuration (.ini) file:**

SERVE RICH TEXT:TRUE

FONT NUMBER 59 = MONOTYPE CORSIVA,i,b,u,fscale:0.05

DEFAULT FONT =Times New Roman,b,fscale:.07

Note that font mappings using either **FONT NUMBER** and/or **DEFAULT
FONT** are ignored if **SERVE RICH TEXT** is not set to TRUE.

In the above example, the CAD text will be served as RTF text into
GeoMedia. If the CAD text is font 59 then it will be displayed in
GeoMedia as:

Monotype Corsiva font, italic, bold, and underlined. The size of the
text in GeoMedia will be a point size derived from the fscale value
(0.05 in this case) where the Point Size = (fscale value)\*(MicroStation
Master Unit Text Height).

So if font 59 text was 147 feet (master units) high in the MicroStation
CAD file. Then the resultant point size in GeoMedia would be 0.05 \*
147=7.35. Since text point sizes must map to integer values, the
resultant pt size in GeoMedia would be 7.

If any other font is found besides font 59, then the Default Font will
be used, in our example: Times New Roman, Bold with a scaling factor of
0.07.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define CAD Server Schema File                        |
| Utility](121424.htm){target="_self"}                                  |
|                                                                       |
| [Define CAD Server Schema                                             |
| File](defcsdcadserversetuputility.htm){target="_self"}                |
|                                                                       |
| [Running Define CAD Server Schema                                     |
| File](defcsdrunningthecadserversetuputi.htm){target="_self"}          |
|                                                                       |
| [CAD Server Definition                                                |
| Workflow](defcsdcadserverdefinitionworkflow.htm){target="_self"}      |
|                                                                       |
| [Menus](menus.htm){target="_self"}                                    |
|                                                                       |
| [Define CAD Server Schema File                                        |
| Dialog](definecadserverschemafiledialogbox.htm){target="_self"}       |
|                                                                       |
| [Select Map Files                                                     |
| Dialog](selectmapfilesdialogbox.htm){target="_self"}                  |
|                                                                       |
| [Select Coordinate System Files                                       |
| Dialog](selectcoordinatesystemfilesdialogbox.htm){target="_self"}     |
|                                                                       |
| [Define Feature Class                                                 |
| Dialog](definefeatureclassdialogbox.htm){target="_self"}              |
|                                                                       |
| [New (Feature Class Definition)                                       |
| Dialog](newfeatureclassdefinitiondialogbox.htm){target="_self"}       |
|                                                                       |
| [Edit Coordinate System to Map Associations                           |
| Dialog](editcoordsystomapassdb.htm){target="_self"}                   |
|                                                                       |
| [Edit Coordinate System to Feature Class Associations                 |
| Dialog](editcoordsystofeaclassdb.htm){target="_self"}                 |
|                                                                       |
| [Edit Feature Class to Map Associations                               |
| Dialog](editfeacltomapassdbhtm.htm){target="_self"}                   |
|                                                                       |
| [Specify Connection Parameters                                        |
| Dialog](specifyconnectionparametersdialogbox.htm){target="_self"}     |
|                                                                       |
| [Primary Unique Key                                                   |
| Dialog](primaryuniquekeydialogbox.htm){target="_self"}                |
|                                                                       |
| [Advanced Database Linkage                                            |
| Dialog](advanceddatabaselinkagedialogbox.htm){target="_self"}         |
|                                                                       |
| [Update Map MBRs Dialog](updatemapmbrsdialogbox.htm){target="_self"}  |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [About Hexagon](573725_3.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_2.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
