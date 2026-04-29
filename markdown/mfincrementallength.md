### MFIncrementalLength Object (Keigan Grid) {#t382160 .heading3}

In raster images, linear features are represented as a sequence of
square cells. These cells can be linked to each other at the subcell
level. One such linkage scheme is implemented by the
[MFIncrementalLinkage](mfincrementallinkage.htm "MFIncrementalLinkage Object (Keigan Grid)"){#h384925
.jumptemplate target="_self"} object. The MFIncrementalLength object
uses as input a map of linear features and creates an output map in
which cell values are linear measurements giving the length of each
cell, based on the same linkage scheme as the
[MFIncrementalLinkage](mfincrementallinkage.htm "MFIncrementalLinkage Object (Keigan Grid)"){#h384925_2
.jumptemplate target="_self"} object and, optionally, on elevation data.

In order to execute the Incremental Length operation, the
[SourceMap](sourcemap_kg_operationlibs_mfincrementallengthobject_p.htm "SourceMap Property (MFIncrementalLength - Keigan Grid)"){#h385328
.jumptemplate target="_self"} property must be defined. The
[ElevationMap](elevationmap_kg_operationlibs_mfincrementallengthobject_p.htm "ElevationMap Property (MFIncrementalLength - Keigan Grid)"){#h385329
.jumptemplate target="_self"} property is optional.

## Properties {#p35311950 .heading2 fragmentid="900"}

- [[ElevationMap](elevationmap_kg_operationlibs_mfincrementallengthobject_p.htm "ElevationMap Property (MFIncrementalLength - Keigan Grid)"){#h385329_2
  .jumptemplate target="_self"}]{#p35311951}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfincrementallengthobject_p.htm "ProgressIndicator Property (MFIncrementalLength - Keigan Grid)"){#h385330
  .jumptemplate target="_self"}]{#p35311952}
- [[ResultMap](resultmap_kg_operationlibs_mfincrementallengthobject_p.htm "ResultMap Property (MFIncrementalLength - Keigan Grid)"){#h385331
  .jumptemplate target="_self"}]{#p35311953}
- [[SourceMap](sourcemap_kg_operationlibs_mfincrementallengthobject_p.htm "SourceMap Property (MFIncrementalLength - Keigan Grid)"){#h385328_2
  .jumptemplate target="_self"}]{#p35311954}

The properties of the MFIncrementalLength object provide the following
information and controls:

- [Specify a map of elevation data.]{#p35311956}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35311957}
- [Define the output map.]{#p35311958}
- [Specify the input map.]{#p35311959}

## Methods {#p35311960 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfincrementallengthobject_m.htm "Execute Method (MFincrementalLength - Keigan Grid)"){#h385332
  .jumptemplate target="_self"}]{#p35311961}

The Execute method results in a new map created according to the
properties of the MFIncrementalLength object.

## Remarks {#p35311963 .heading2 fragmentid="146480"}

 

## Sample Form Layout and Code {#p35311965 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalLength object.

This form is an example interface for the object

![](385326.gif){#f385326 .embeddedgiffiletemplate height="752"
width="1868" vspace="0" hspace="0" align="bottom" border="0"}\
\
This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfincrementallengthobject_m.htm "Execute Method (MFincrementalLength - Keigan Grid)"){#h385332_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.\

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
