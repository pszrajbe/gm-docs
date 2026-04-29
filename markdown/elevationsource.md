##### ElevationSource (SourceFeature - Keigan Grid) {#t382234 .heading5}

ElevationSource property is an enumeration that indicates the source of
the elevation data for the InputRecordset property.

## Syntax {#p35320344 .heading2 fragmentid="5002"}

`object.ElevationSource`{.monospace}

## Elements {#p35320346 .heading2 fragmentid="321635"}

*object*

Required. The
[SourceFeature](sourcefeature_object.htm "SourceFeature Object (Keigan Grid)"){#h385441
.jumptemplate target="_self"} object.

## DataType {#p35320349 .heading2 fragmentid="417352"}

SourceFeature.ElevationType, read-write

## Remarks {#p35320351 .heading2 fragmentid="146480"}

The valid values for this property are *Geometry* or *Attribute*. If the
value is *Geometry*, then geometry z values will be used for the
elevation source in the InputRecordset property. If the value for this
property is *Attribute*, then the value from the field in the
InputRecordset property specified by the string in the AttributeName
property will be used for the elevation source.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
