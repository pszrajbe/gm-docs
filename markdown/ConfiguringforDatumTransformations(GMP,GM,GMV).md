#### Configuring for Datum Transformations {#t285395 .heading4}

To convert data between two coordinate systems that are based on
different horizontal or vertical geodetic datums, you need one or more
*datum transformations*. The software uses the *autodt.ini* file to
generate datum transformations during the building of coordinate-system
transformation paths, such as the path between a display coordinate
system and a storage coordinate system. The *autodt.ini* file is in the
*C:\\Program Files (x86)\\Hexagon\\GeoMedia
Professional\\Program\\PrivateAssemblies\\Config* folder.

When datum transformation is needed to go between a specific set of
datums, the entries from this file are used to create a network graph of
the datum transformation possibilities and the shortest path through the
graph is used to choose the set of datum transformations that you want.
When building the graph, the software processes this file in order from
top to bottom. Where more than one file entry exists to transform
between a given set of datums, only the first entry will be used.

You can cause a different model or definition to be used by changing the
order of the entries in the *autodt.ini* file. You can also define new
entries for many models, if you have access to the parameters for these
models that suit your needs. The Second Degree Conformal Polynomial
model may be used to achieve a 2D Helmert transformation. All datum
transformation models can transform in both the forward and inverse
directions.

For example, an entry that begins \"csgdNAD27,
csvdNAVD88,csgdNAD83,csvdNAVD88, . . .\" will match a search for a
transformation to go from NAD83 to NAD27 as well as a transformation
from NAD27 to NAD83.

Details of the syntax for model-specific parameters are included as
comments in the *autodt.ini* file. The general syntax for all entries in
this file is as follows:

``` preformatted
ForwardInputHorizontalDatum,ForwardInputVerticalDatum,ForwardOutputHorizontalDatum,ForwardOutputVerticalDatum,
DatumTransModelType[,model-specific-parameters...]
```

- Fields are separated by a comma (,).
- A semicolon (**;**) in the first column denotes a comment line.
- Horizontal datums are defined using the ASCII mnemonics from the
  CSGeodeticDatumConstants enumeration and named horizontal datum names
  from the *NamedHDatum.ini* configuration file.
- Vertical datums are defined using the ASCII mnemonics from the
  CSVerticalDatumConstants enumeration.
- Datum-transformation-model types are defined using the ASCII mnemonics
  from the CSDatumTransformationModelConstants enumeration.
- This file is never localized for different languages, rather, it is
  always interpreted in English (it uses the comma for the field
  separator and the dot for the decimal character). No thousands
  grouping character is used.
- Floating point values are never written in scientific notation.

``` preformatted-small
```

When you make changes to the *autodt.ini* file, they do not affect any
process that is currently running. This is because the coordinate
transformation software only reads the file once at start-up time; so if
the file is altered afterwards, the process does not know about the
alteration until the next time the process is run.

In addition, when you make changes to the *autodt.ini* file, they do not
affect multi-coordinate system transformations that have already been
persisted in a product\'s data store. This is because the coordinate
transformation software only uses the *autodt.ini* file to build new
datum transformations. Any datum transformations that have already been
created and saved will not be affected by the changes to the
*autodt.ini* file.

![reference_icon](reference_icon.png){#f770312
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} See \"[Datum Transformation
Models](285405.htm "Datum Transformation Models"){#h285627 .jumptemplate
target="_self"}\" within the Coordinate System Information appendix for
a list of datum-transformation models the software supports.

+-----------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                          |
|                                                                                   |
| [Working with Coordinate Systems](285428.htm){target="_self"}                     |
|                                                                                   |
| [Geodetic Information](GeodeticInformation-CSS.htm){target="_self"}               |
|                                                                                   |
| [Storage Units](286298.htm){target="_self"}                                       |
|                                                                                   |
| [Default Values](286299.htm){target="_self"}                                      |
|                                                                                   |
| [Defining or Editing a Coordinate System                                          |
| File](defining_or_editing_a_coordinate_system_file.htm){target="_self"}           |
|                                                                                   |
| [Creating Coordinate-System Files from Design                                     |
| Files](CreatingCoordinate-SystemFilesfromDesignFiles(GMP,GM).htm){target="_self"} |
+-----------------------------------------------------------------------------------+
