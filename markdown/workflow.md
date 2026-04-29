### Workflow {#t121585 .heading3}

### Workflow Overview {#workflow-overview .heading3}

The **Define Text File Server Format File** utility provides a Graphical
User Interface for defining the format of the input data file. It saves
the format that you define as a *.tfd* (text file server format
definition) file. You must give this *.tfd* file as input in addition to
the input data file while connecting to the Text File data server. The
*.tfd* file defines the format of the input file in a way the Text File
data server understands.

## Supported Formats {#supported-formats .heading2}

A pre-built *Normal.tfd* file is delivered along with the product in the
GeoMedia Professional *\\Templates\\TextFormatDefinition* folder. The
"*Normal.tfd*" file is a default blank template.

There are five types of ASCII file formats that can be defined using the
utility. Examples follow:

**1.** Delimited, uniform, and single coordinate per row:

        KC117,273.000,392179.000,3188853.000,3271.767

        KC117,283.000,392056.000,3188636.000,3277.066

        KC117,293.000,391934.000,3188419.000,3278.399

        KC117,303.000,391812.000,3188201.000,3279.732

        KC117,313.000,391689.000,3187984.000,3280.000

        KC117,353.000,391224.000,3187102.000,3238.399

        KC117,363.000,391109.000,3186881.000,3236.400

        KC117,373.000,391001.000,3186656.000,3235.060

        KC117,383.000,390894.000,3186430.000,3233.883

        KC117,393.000,390789.000,3186204.000,3232.706

        KC117,403.000,390685.000,3185977.000,3232.000

        KC117,413.000,390582.000,3185751.000,3232.000

        KC117,423.000,390476.000,3185525.000,3232.000

**2.**  Delimited, non-uniform and single coordinate per row.

The following snippet of the text file has some rows starting with the
line identifier "SS". The format definition file (*.tfd*) can be set up
to read only those rows that contain the identifier "SS":

        CO, C:\\File1.mwd

        CO, Downloaded 16-Aug-94 14:21:43

        CO, Software: AP700 version: 1.03

        CO, Instrument: Nikon DTM730

        CO, Dist Units: Feet INTL

        CO, Angle Units: Degrees

        CO, Attributes:FCOUNTY,FROUTE,FSEG,FOFFSET,FLENGTH,FDIR,

                            FDATE,FLATSIG,FLONGSIG

        SS,20,0079,1364,0,52,1,20010706,41:28:53.11200,- 80:09:59.76000

        SS,20,0079,1364,52,52,1,20010706,41:28:53.61600,- 80:09:59.76000

        SS,20,0079,1364,105,52,1,20010706,41:28:54.15600,-
80:09:59.72400

        SS,20,0079,1364,158,52,1,20010706,41:28:54.66000,-
80:09:59.68800

        SS,20,0079,1364,211,52,1,20010706,41:28:55.20000,-
80:09:59.68800

        SS,20,0079,1364,264,52,1,20010706,41:28:55.74000,-
80:09:59.65200

        SS,20,0079,1364,316,52,1,20010706,41:28:56.24400,-
80:09:59.65200

        SS,20,0079,1364,369,52,1,20010706,41:28:56.74800,-
80:09:59.65200

        SS,20,0079,1364,422,52,1,20010706,41:28:57.25200,-
80:09:59.65200

        SS,20,0079,1364,475,52,1,20010706,41:28:57.79200,-
80:09:59.61600

        SS,20,0079,1364,528,52,1,20010706,41:28:58.29600,-
80:09:59.58000

**3.**  Delimited, non-uniform, and multiple coordinates per row.

The following snippet of the text file has multiple coordinates per row,
making it non-uniform:

        14,25,35.11,-106.61,35.25,-106.56,35.33,-
106.51,35.39,-106.43,35.51,-106.23...

        15,90,42.68,-73.85,42.73,-73.9,42.75,-73.93

        16,40,36.03,-78.98,36,-78.95,35.99,-78.92,35.95,-
78.88,35.9,-78.87,35.87,-78.85...

        17,20,32.34,-88.79,32.34,-88.77,32.34,-88.74,32.34,-
88.68,32.35,-88.67...

        18,70,40.18,-80.25,40.18,-80.22,40.16,-80.21,40.16,- 80.19

        19,35,32.07,-97.08,32.28,-97.16,32.36,-97.18,32.42,-
97.22,32.47,-97.27

        20,80,41.02,-102.14,41.05,-102.01,41.11,-
101.72,41.12,-101.66,41.1,-101.38....

        21,35,32.65,-96.81,32.55,-96.82,32.5,-96.82,32.41,-
96.87,32.35,-96.87

        22,80,38.57,-121.47,38.57,-121.57,38.55,-
121.68,38.51,-121.75,38.38,-121.93....

        23,10,32.23,-106.69,32.15,-106.65,32.05,-106.59,32,-
106.58,32,-106.58,31.95,-106.57..

        24,5,38.57,-121.47,38.62,-121.51,38.64,-121.52,38.67,-
121.56,38.67,-121.72...

**4.** Fixed-width, uniform, and single coordinates per row:

       KC117   273.000 392179.000      3188853.000     3271.767

       KC117   283.000 392056.000      3188636.000     3277.066

       KC117   293.000 391934.000      3188419.000     3278.399

       KC117   303.000 391812.000      3188201.000     3279.732

       KC117   313.000 391689.000      3187984.000     3280.000

       KC117   353.000 391224.000      3187102.000     3238.399

       KC117   363.000 391109.000      3186881.000     3236.400

       KC117   373.000 391001.000      3186656.000     3235.060

       KC117   383.000 390894.000      3186430.000     3233.883

       KC117   393.000 390789.000      3186204.000     3232.706

       KC117   403.000 390685.000      3185977.000     3232.000

       KC117   413.000 390582.000      3185751.000     3232.000

       KC117   423.000 390476.000      3185525.000     3232.000

**5.** Fixed-width, non-uniform, and single coordinate per row.

The following snippet is a portion of the text file data that has
attributes on a different row from those of the coordinate information,
thus making the column format as "combination", which means the
attributes are delimited and coordinates are fixed-width.

In the snippet below, the attributes are on the first row followed by
coordinates which are on the same line. The data represents a Boundary
Geometry with holes in it. The \* marker is a hole marker (also called
interior boundary marker) which can be on a line by itself or on the
same line as the first coordinate of the polygon it identifies,
preceding that coordinate. The EOC is End Of Coordinate marker which is
used to identify the end of coordinates for a particular feature.

       10,    OAK

        566238.02  5088688.48

        565795.01  5088200.50

        564846.53  5088207.34

        564413.99  5088340.63

        564564.85  5088739.13

        565097.46  5088917.52

        565577.02  5089149.37

        566220.59  5088705.55

        566238.02  5088688.48

        \*

        565235.76  5088884.53

        565339.02  5088902.92

        565234.82  5088970.79

        565235.76  5088884.53

        \*

        565825.36  5088580.43

        565927.49  5088702.33

        565821.59  5088925.47

        565806.80  5088701.00

        565773.26  5088614.37

        565825.36  5088580.43

        EOC   

### Flow Diagram {#flow-diagram .heading3}

The possible sequences of wizard panels and dialogs would be as follows.
The numbers are used for clarity.

![](o121586.png){#f121586 .hgdalloutputslinkedgeomediatemplate
height="293" width="632" vspace="0" hspace="0" align="bottom"
border="0"}

The six types of input files supported by the utility take the paths as
given below. The numbers indicate the wizard panels as described in the
above diagram.

1\. Delimited, uniform and single coordinate per row -- 1,3,5,6

2\. Delimited, non-uniform and single coordinate per row -- 1,2,3,5,6

3\. Delimited, non-uniform and multiple coordinates per row -- 1,2,3,5,6

4\. Fixed-width, uniform and single coordinate per row -- 1,4,5,6

5\. Fixed-width, non-uniform and single coordinate per row -- 1,2,4,5,6

6\. Combination, non-uniform and single coordinate per row --
1,2,3,4,5,6

### Example Workflow {#example-workflow .heading3}

Using the **Define Text File Server Format File** utility, the following
workflow describes the steps to define the *.tfd* format file for the
delimited, non-uniform, and single coordinate per row dataset given
below.

The snippet file mentioned under delimited, non-uniform and single
coordinate per row format file type has header information followed by
attribute and coordinate information on the same line.

        SS,20,0079,1364,0,52,1,20010706,41:28:53.11200,- 80:09:59.76000

        SS,20,0079,1364,52,52,1,20010706,41:28:53.61600,- 80:09:59.76000

        SS,20,0079,1364,105,52,1,20010706,41:28:54.15600,-
80:09:59.72400

1.  Using the **Define Text File Server Format File** utility, open a
    new file. The utility consists of two primary parts, an application
    window with menus, and a wizard invoked from the Text Format
    Definition menu item. In the application window, select **File \>
    New**. Select the Normal*.tfd* template file to open the wizard.

    ![](o121587.png){#f121587 .hgdalloutputslinkedgeomediatemplate
    height="425" width="672" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Define File Type Definition: The snippet file data consists of
    centerline point location markers as collected from a GPS unit. The
    text data has header information followed by attribute and
    coordinate information on the same line. The attribute and
    coordinate information are comma delimited. Since they have
    attribute and coordinate types of data, this makes the row format
    non-uniform. The **Start row** text box control is used to specify
    the row number from which the data is to be imported. This helps in
    avoiding any header information or comment rows.

    ![](o121588.png){#f121588 .hgdalloutputslinkedgeomediatemplate
    height="425" width="672" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Non-uniform Row Definition: This panel is used to define the
    non-uniform data as displayed in preview window. In the **Include**
    frame, you specify to include **Rows that contain** 'SS'.

    ![](o121589.png){#f121589 .hgdalloutputslinkedgeomediatemplate
    height="425" width="672" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Delimited Data Definition: On this panel, you identify the type of
    delimiters. The input file is a comma delimited file. The **Start of
    row column** is used to specify the point in the row from where the
    data is read. The default is 1.

     ![](o121590.png){#f121590 .hgdalloutputslinkedgeomediatemplate
    height="425" width="672" vspace="0" hspace="0" align="bottom"
    border="0"} 

5.  Define Geometry Definition: In the Geometry definition panel,
    navigate across the geometry columns in the preview pane, and set
    the column numbers for the following geometry properties:

    X/Lon/E-W Axis

    Y/Lat/N-S Axis

    ![](o121591.png){#f121591 .hgdalloutputslinkedgeomediatemplate
    height="425" width="672" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  Define Attributes:  In the Attribute Definition panel, set the
    attribute names, and from the attribute data type option, select the
    appropriate data type for each attribute name. The size of the
    attribute is set only for text attributes and is disabled for all
    other cases. The default value is 20.

    The attributes of only the first record are displayed in the preview
    window (if the attributes are present on different row(s) than the
    coordinates).

    ![](o121592.png){#f121592 .hgdalloutputslinkedgeomediatemplate
    height="425" width="672" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  Integration of the input data file along with the format definition
    file (*.tfd*) in the GeoMedia environment: The Text File Data Server
    imports the text data using the format definition file. Make a new
    connection of Text File type, and supply the input text file, the
    format definition file, and the coordinate system file (*.csf*).

    ![](o121593.png){#f121593 .hgdalloutputslinkedgeomediatemplate
    height="319" width="577" vspace="0" hspace="0" align="bottom"
    border="0"}

### Limitations {#limitations .heading3}

- Multi-file formats cannot be defined using the utility. Only
  single-file formats are supported.
- Only one feature class per file can be defined using the utility.
- Multiple geometry fields within a feature class are not supported.
- Collection geometries are not supported.
- Arc geometries are not supported.
- Boundary geometries are supported for "single coordinate per row"
  format only.
- Datasets having multiple coordinates per row and the attribute
  information after the coordinates are not supported.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Text File Server Format File                  |
| Utility](121582.htm){target="_self"}                                  |
|                                                                       |
| [Introduction](introduction.htm){target="_self"}                      |
|                                                                       |
| [File Type Definition](file_type_definition.htm){target="_self"}      |
|                                                                       |
| [Non Uniform Row                                                      |
| Definition](non_uniform_row_definition.htm){target="_self"}           |
|                                                                       |
| [Fixed Width Data                                                     |
| Definition](fixed_width_data_definition.htm){target="_self"}          |
|                                                                       |
| [Delimited Data                                                       |
| Definition](delimited_data_definition.htm){target="_self"}            |
|                                                                       |
| [Geometry Definition -                                                |
| Point](geometry_definition_point.htm){target="_self"}                 |
|                                                                       |
| [Geometry Definition - Line and                                       |
| Area](geometry_definition_-_line_and_area.htm){target="_self"}        |
|                                                                       |
| [Attribute Definition](attribute_definition.htm){target="_self"}      |
|                                                                       |
| [About Hexagon](573725_8.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_7.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
