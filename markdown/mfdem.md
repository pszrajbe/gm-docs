### MFDem Object (Keigan Grid) {#t382686 .heading3}

A DEM (Digital Elevation Model) is a digital file of terrain heights,
usually recorded at the intersections of a regularly spaced grid. The
MFDem object uses as input a DEM in USGS (United States Geologic Survey)
format and creates as output a file having the same data content, but in
.mfm format. The input file must have a \".dem\" extension. The output
file data type will be either fixed-point or floating-point, depending
on the data type of the input file.

When a DEM is imported, a map geometry is generated based on the
coordinates specified in the input file. The name of the UTM Zone number
and datum will be incorporated in the geometry name of the imported map.

To translate a file from .dem to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mfdemobject_m.htm "ImportMap Method (MFDem - Keigan Grid)"){#h386139
.jumptemplate target="_self"} method, the
[FileName](filename_kg_translatorlibs_mfdemobject_p.htm "FileName Property (MFDem - Keigan Grid)"){#h383335
.jumptemplate target="_self"} property must be defined.

## Properties {#p35380457 .heading2 fragmentid="900"}

- [[FileName](filename_kg_translatorlibs_mfdemobject_p.htm "FileName Property (MFDem - Keigan Grid)"){#h383335_2
  .jumptemplate target="_self"}]{#p35380458}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfdemobject_p.htm "ProgressIndicator Property (MFDem - Keigan Grid)"){#h386140
  .jumptemplate target="_self"}]{#p35380459}
- [[ResultMap](resultmap_kg_translatorlibs_mfdemobject_p.htm "ResultMap Property (MFDem - Keigan Grid)"){#h386141
  .jumptemplate target="_self"}]{#p35380460}

The properties of the MFDem object provide the following information and
controls:

- [Give the name of the file to be imported.]{#p35380462}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35380463}
- [Define the output map.]{#p35380464}

## Methods {#p35380465 .heading2 fragmentid="58763"}

- [[ImportMap](importmap_kg_translatorlibs_mfdemobject_m.htm "ImportMap Method (MFDem - Keigan Grid)"){#h386139_2
  .jumptemplate target="_self"}]{#p35380466}

The methods of the MFDem object provide the following controls and
information:

- [Translate a DEM in USGS format, producing a file in *.mfm*
  format.]{#p35380468}

## Remarks {#p35380469 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
