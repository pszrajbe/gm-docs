##### Import an GMT ASCII File {#t367245 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

A file in GeoMedia Terrain ASCII format consists of a ASCII text file
containing a TAB-delimited grid of cell values, and having the file
extension \".asc.\" Coordinate system information (either geographic or
projection) is supplied by a separate Coordinate System File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

### Inputs {#inputs .heading3}

Files of type GeoMedia Terrain ASCII must be imported using the **Import
single file** option. Both a **Source file** and **Coordinate System
File** must be specified. Clicking **Next** brings up an intermediate
dialog box that requires user input before proceeding with the import
process.

Because the file extension \".asc\" is not unique to GeoMedia Terrain
ASCII files, the **File Type(s) Found** dialog requires the user to
specify which file format is being imported. Select GeoMedia Terrain
ASCII and click **OK.**

The Coordinate System File field will now become active. Click browse to
navigate to the location of the *.csf* file that was generated for the
Terrain ASCII file you are importing. Click **Next** to import the file.
Depending on the size of the file being imported, this command could
take from a few seconds to several minutes.

In the Select/Rename destination Study Area(s) window, set the name of
the Study Area and the new Grid layer then click **Next**.

Review the Import file(s) report window then click **Finished**.

### Examining GeoMedia Terrain ASCII File Formats {#examining-geomedia-terrain-ascii-file-formats .heading3}

There are two ASCII formats accepted by the GeoMedia Terrain ASCII Grid
Server, XYZ Elevation Posts and Z Elevation Posts. In each format there
is a header, which is immediately followed by data. There should be no
blank lines between the data and the header. Also, in each case whenever
X and Y components use degrees to specify location coordinates and/or
resolution, the decimal format must be used. For GeoMedia Terrain 5.0,
the elevation points MUST be a REGULARLY SPACED grid.

#### XYZ Elevation Posts {#xyz-elevation-posts .heading4}

The first ASCII format accepted by the ASCII Grid Server will contain a
header specifying the following: a) format as \"ASCII POINT GRID\", b)
Vertical units of measure, c) Void value that will be used to indicate
void elevations (Z values), d) Vertical datum, and e) Delimiter, which
is optional (used to separate XYZ values). The elevation points will
immediately follow the header. The X, Y, and Z coordinates of an
elevation point will be delimited by a comma.

#### ASCII POINT GRID {#ascii-point-grid .heading4}

DELIM = ? //optional - default is comma \*

VUOM=m // either meters or feet(symbol \"ft\" to specify feet, \"m\" to
specify meter)

VOID = n // n is numeric.

VERTICALDATUM = ??? // can be \"MSL\" or \"NGVD29\" or \"NAVD88\"

x1,y1,z1

x1,y2,z2

x1,y3,z3

x2,y1,z4

x2,y2,z5

x2,y3,z6

x3,y1,z7

x3,y2,z8

x3,y3,z9

\* The delimiter can be a comma (,), colon (:), semicolon(;), space, or
pipe (\|). If not specified, the default is assumed to be a comma. It
should not matter if the data ia row or column major; either X or Y may
vary more quickly. The grid server will use the .csf file to determine
the coordinate projections and must derive items, such as origin,
spacing, number rows, and number columns, by looking at repetition in
the data.

The file should not have the same character as the delimiter and the
decimal separator (which depends on the locale settings of the system).
This might happen when both decimal separators are commas. When such a
situation arises, a different delimiter should be used to separate XYZ
values.

#### Z Elevation Posts {#z-elevation-posts .heading4}

A more compact format is to present only the Z elevation values and to
derive the location based on row and column. Data in this format
requires more header information to work. The first row in the header
will specify the format as \"ASCII Z GRID\". This is followed by
information about origin, resolution of X and Y components, scan
pattern, and number of rows and columns. Apart from this, the header
will also contain Vertical UOM information (feet or meters only) and a
VOID value definition that will be used to represent void elevation
values in the data.

### ASCII Z GRID {#ascii-z-grid .heading3}

XORIGIN = xlocation

YORIGIN = ylocation // degrees or meters based on .csf

NUMROWS = number rows

NUMCOLUMNS = number columns

ROWSPACING = row spacing

COLUMNSPACING = column spacing

SCANORIGIN=?? // ?? can be either of (TL,TR, BL, BR) (TL=TopLeft)

ORDER=row // or column

VUOM=ft or m //(symbol \"ft\" to specify feet, \"m\" to specify meter)

VOID=n // n is numeric

VERTICALDATUM = ??? // ??? can be \"MSL\" or \"NGVD29\" or \"NAVD88\"

z1

z2

..

zn
