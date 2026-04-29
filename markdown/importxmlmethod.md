##### ImportXMLMethod (MFLegendView - Keigan Grid) {#t381724 .heading5}

#  {#p35250102 .heading1 fragmentid="1"}

The ImportXML method is used to read the legend information from the
file specified by *filename*.

## Syntax {#p35250104 .heading2 fragmentid="5002"}

`object.ImportXML(filename)`{.monospace}

## Elements {#p35250106 .heading2 fragmentid="321635"}

*object*

Required. The
[MFLegendView](mflegendview.htm "MFLegendView Object (Keigan Grid)"){#h384610
.jumptemplate target="_self"} object.

*(filename)*

Required. This input parameter is of type BSTR.

## Remarks {#p35250111 .heading2 fragmentid="146480"}

In cases where a zone value element on the legend does not match a zone
value element in the XML file, the color and text information in the
legend will not be modified.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
