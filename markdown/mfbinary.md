### MFBinary Object (Keigan Grid) {#t382633 .heading3}

The MFBinary object is used to import and export raw binary raster map
data. Raster map files created by Macintosh, Windows, DOS, UNIX, and
other platforms can be translated. Files for import must be uncompressed
and have a \".bin\" extension. Legend text cannot be imported or
exported with this translator.

To translate from binary to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mfbinaryobject_m.htm "ImportMap Method (MFBinary - Keigan Grid)"){#h386055
.jumptemplate target="_self"} method, the
[ByteOrder](byteorder_kg_translatorlibs_mfbinaryobject_p.htm "ByteOrder Property (MFBinary - Keigan Grid)"){#h386056
.jumptemplate target="_self"},
[BytesPerDatum](bytesperdatum.htm "BytesPerDatum Property (MFBinary - Keigan Grid)"){#h386057
.jumptemplate target="_self"},
[Columns](columns_kg_mftranslatorlib_mfbinaryobject_p.htm "Columns Property (MFBinary - Keigan Grid)"){#h386058
.jumptemplate target="_self"},
[FileName](filename_kg_translatorlibs_mfbinaryobject_p.htm "FileName Property (MFBinary - Keigan Grid)"){#h386059
.jumptemplate target="_self"},
[HeaderSize](headersize.htm "HeaderSize Property (MFBinary - Keigan Grid)"){#h386060
.jumptemplate target="_self"},
[LinePostTrim](lineposttrim.htm "LinePostTrim Property (MFBinary - Keigan Grid)"){#h386061
.jumptemplate target="_self"},
[LinePreTrim](linepretrim.htm "LinePreTrim Property (MFBinary - Keigan Grid)"){#h386062
.jumptemplate target="_self"},
[Rows](rows_kg_translatorlibs_mfbinaryobject_p.htm "Rows Property (MFBinary - Keigan Grid)"){#h386063
.jumptemplate target="_self"}, and
[ValueType](valuetype_kg_translatorlibs_mfbinaryobject_p.htm "ValueType Property (MFBinary - Keigan Grid)"){#h386064
.jumptemplate target="_self"} properties must be defined. When the input
file is in BIL (Bands Interleaved by Line) format the
[LineSkip](lineskip.htm "LineSkip Property (MFBinary - Keigan Grid)"){#h386065
.jumptemplate target="_self"} property must also be defined. Depending
on the values of the
[BytesPerDatum](bytesperdatum.htm "BytesPerDatum Property (MFBinary - Keigan Grid)"){#h386057_2
.jumptemplate target="_self"} and
[ValueType](valuetype_kg_translatorlibs_mfbinaryobject_p.htm "ValueType Property (MFBinary - Keigan Grid)"){#h386064_2
.jumptemplate target="_self"} properties, the
[Decimals](decimals_kg_translatorlibs_mfbinaryobject_p.htm "Decimals Property (MFBinary - Keigan Grid)"){#h386066
.jumptemplate target="_self"} and
[Unsigned](unsigned.htm "Unsigned Property (MFBinary - Keigan Grid)"){#h386067
.jumptemplate target="_self"} properties may also have to be defined.

To translate from .mfm to binary format using the
[ExportMap](exportmap_kg_translatorlibs_mfbinaryobject_m.htm "ExportMap Method (MFBinary - Keigan Grid)"){#h386068
.jumptemplate target="_self"} method, the
[ByteOrder](byteorder_kg_translatorlibs_mfbinaryobject_p.htm "ByteOrder Property (MFBinary - Keigan Grid)"){#h386056_2
.jumptemplate target="_self"},
[BytesPerDatum](bytesperdatum.htm "BytesPerDatum Property (MFBinary - Keigan Grid)"){#h386057_3
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_translatorlibs_mfbinaryobject_p.htm "SourceMap Property (MFBinary - Keigan Grid)"){#h386069
.jumptemplate target="_self"},
[ValueType](valuetype_kg_translatorlibs_mfbinaryobject_p.htm "ValueType Property (MFBinary - Keigan Grid)"){#h386064_3
.jumptemplate target="_self"}, and
[VoidRecoding](voidrecoding.htm "VoidRecoding Property (MFBinary - Keigan Grid)"){#h386070
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35371533 .heading2 fragmentid="900"}

- [[ByteOrder](byteorder_kg_translatorlibs_mfbinaryobject_p.htm "ByteOrder Property (MFBinary - Keigan Grid)"){#h386056_3
  .jumptemplate target="_self"}]{#p35371534}
- [[BytesPerDatum](bytesperdatum.htm "BytesPerDatum Property (MFBinary - Keigan Grid)"){#h386057_4
  .jumptemplate target="_self"}]{#p35371535}
- [[Columns](columns_kg_mftranslatorlib_mfbinaryobject_p.htm "Columns Property (MFBinary - Keigan Grid)"){#h386058_2
  .jumptemplate target="_self"}]{#p35371536}
- [[Decimals](decimals_kg_translatorlibs_mfbinaryobject_p.htm "Decimals Property (MFBinary - Keigan Grid)"){#h386066_2
  .jumptemplate target="_self"}]{#p35371537}
- [[FileName](filename_kg_translatorlibs_mfbinaryobject_p.htm "FileName Property (MFBinary - Keigan Grid)"){#h386059_2
  .jumptemplate target="_self"}]{#p35371538}
- [[HeaderSize](headersize.htm "HeaderSize Property (MFBinary - Keigan Grid)"){#h386060_2
  .jumptemplate target="_self"}]{#p35371539}
- [[LinePostTrim](lineposttrim.htm "LinePostTrim Property (MFBinary - Keigan Grid)"){#h386061_2
  .jumptemplate target="_self"}]{#p35371540}
- [[LinePreTrim](linepretrim.htm "LinePreTrim Property (MFBinary - Keigan Grid)"){#h386062_2
  .jumptemplate target="_self"}]{#p35371541}
- [[LineSkip](lineskip.htm "LineSkip Property (MFBinary - Keigan Grid)"){#h386065_2
  .jumptemplate target="_self"}]{#p35371542}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfbinaryobject_p.htm "ProgressIndicator Property (MFBinary - Keigan Grid)"){#h386071
  .jumptemplate target="_self"}]{#p35371543}
- [[ResultMap](resultmap_kg_translatorlibs_mfbinaryobject_p.htm "ResultMap Property (MFBinary - Keigan Grid)"){#h386072
  .jumptemplate target="_self"}]{#p35371544}
- [[Rows](rows_kg_translatorlibs_mfbinaryobject_p.htm "Rows Property (MFBinary - Keigan Grid)"){#h386063_2
  .jumptemplate target="_self"}]{#p35371545}
- [[SourceMap](sourcemap_kg_translatorlibs_mfbinaryobject_p.htm "SourceMap Property (MFBinary - Keigan Grid)"){#h386069_2
  .jumptemplate target="_self"}]{#p35371546}
- [[Unsigned](unsigned.htm "Unsigned Property (MFBinary - Keigan Grid)"){#h386067_2
  .jumptemplate target="_self"}]{#p35371547}
- [[ValueType](valuetype_kg_translatorlibs_mfbinaryobject_p.htm "ValueType Property (MFBinary - Keigan Grid)"){#h386064_4
  .jumptemplate target="_self"}]{#p35371548}
- [[VoidRecoding](voidrecoding.htm "VoidRecoding Property (MFBinary - Keigan Grid)"){#h386070_2
  .jumptemplate target="_self"}]{#p35371549}
- [[VoidRecodingType](voidrecodingtype.htm "VoidRecodingType Property (MFBinary - Keigan Grid)"){#h386073
  .jumptemplate target="_self"}]{#p35371550}

The properties of the MFBinary object provide the following information
and controls:

- [Specify the byte order of data.]{#p35371552}
- [Specify the number of bytes per datum.]{#p35371553}
- [Specify the number of columns in the map/image.]{#p35371554}
- [Specify the number of decimal places to the right of the decimal
  point.]{#p35371555}
- [Give the file name of the file to be imported or of the file
  resulting from exporting an .*mfm* file.]{#p35371556}
- [Specify the number of bytes in the file header.]{#p35371557}
- [Specify the number of non-data bytes at the end of each
  line.]{#p35371558}
- [Specify the number of non-data bytes at the beginning of each
  line.]{#p35371559}
- [For Band Interleaved files, give the number of bands to skip to get
  the desired band.]{#p35371560}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35371561}
- [Define the output map.]{#p35371562}
- [Specify the number of rows in the map/image.]{#p35371563}
- [Specify the input map.]{#p35371564}
- [A flag indicating whether values are signed or unsigned
  numbers.]{#p35371565}
- [Specify whether data values are fixed-point or
  floating-point.]{#p35371566}
- [Specify a new value to assign to all cells having the value
  [![](arrowright.gif){#i388396 .expandicon
  border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
  .expandingblocktemplate target="_self"} when a *.mfm* file is
  translated to binary format.]{#p35371567}

  ::: {#d388396 .expandingblock style="display:none"}
  Void is a special map data value indicating the absence of data.
  :::
- [Specify the data type of the new data value assigned to cells in the
  binary file, which, in the .*mfm* map, have value Void.]{#p35371568}

## Methods {#p35371569 .heading2 fragmentid="58763"}

- [[ExportMap](exportmap_kg_translatorlibs_mfbinaryobject_m.htm "ExportMap Method (MFBinary - Keigan Grid)"){#h386068_2
  .jumptemplate target="_self"}]{#p35371570}
- [[ImportMap](importmap_kg_translatorlibs_mfbinaryobject_m.htm "ImportMap Method (MFBinary - Keigan Grid)"){#h386055_2
  .jumptemplate target="_self"}]{#p35371571}

The methods of the MFBinary object provide the following controls and
information:

- [Translate a file in .*mfm* format, producing a file in binary
  format.]{#p35371573}
- [Translate a file in raw binary raster format, producing a file in
  .*mfm* format.]{#p35371574}

## Remarks {#p35371575 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35371576 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFBinary object.

This form is an example interface for the
[ImportMap](importmap_kg_translatorlibs_mfbinaryobject_m.htm "ImportMap Method (MFBinary - Keigan Grid)"){#h386055_3
.jumptemplate target="_self"} method of the object:\\

![](386053.gif){#f386053 .embeddedgiffiletemplate height="249"
width="439" vspace="0" hspace="0" align="bottom" border="0"}\

This code section illustrates setting up for the
[ImportMap](importmap_kg_translatorlibs_mfbinaryobject_m.htm "ImportMap Method (MFBinary - Keigan Grid)"){#h386055_4
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35371581 .preformatted-small fragmentid="1370946"}
'create the translator object
```

``` {#p35371582 .preformatted-small fragmentid="1370947"}
Dim trBIN As MFBinary
```

``` {#p35371583 .preformatted-small fragmentid="1370948"}
Set trBIN = New MFBinary
```

``` {#p35371584 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371585 .preformatted-small fragmentid="1370949"}
'sFileName is the name of the file to be translated
```

``` {#p35371586 .preformatted-small fragmentid="1370950"}
trBIN.FileName = sFileName
```

``` {#p35371587 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371588 .preformatted-small fragmentid="1370951"}
'set The Byte order for the Binary file
```

``` {#p35371589 .preformatted-small fragmentid="1370952"}
Select Case cboByteOrder.ListIndex
```

``` {#p35371590 .preformatted-small fragmentid="1370953"}
    Case 0
```

``` {#p35371591 .preformatted-small fragmentid="1370954"}
'User selected Macintosh/Motorola
```

``` {#p35371592 .preformatted-small fragmentid="1370955"}
        trBIN.ByteOrder = mfBigEndian 
```

``` {#p35371593 .preformatted-small fragmentid="1370956"}
    Case 1
```

``` {#p35371594 .preformatted-small fragmentid="1370957"}
'User selected Windows/Intel
```

``` {#p35371595 .preformatted-small fragmentid="1370958"}
        trBIN.ByteOrder = mfLittleEndian 
```

``` {#p35371596 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35371597 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371598 .preformatted-small fragmentid="1370959"}
'set Value Type property
```

``` {#p35371599 .preformatted-small fragmentid="1370960"}
Select Case cboSize.ListIndex
```

``` {#p35371600 .preformatted-small fragmentid="1370961"}
    Case 0 To 4
```

``` {#p35371601 .preformatted-small fragmentid="1370962"}
        trBIN.ValueType = mfFixed
```

``` {#p35371602 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35371603 .preformatted-small fragmentid="1370963"}
        trBIN.ValueType = mfFloat
```

``` {#p35371604 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35371605 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371606 .preformatted-small fragmentid="1370964"}
'set Unsigned property
```

``` {#p35371607 .preformatted-small fragmentid="1370960"}
Select Case cboSize.ListIndex
```

``` {#p35371608 .preformatted-small fragmentid="1370965"}
    Case 0 Or 2 Or 4
```

``` {#p35371609 .preformatted-small fragmentid="1370966"}
        trBIN.Unsigned = True
```

``` {#p35371610 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35371611 .preformatted-small fragmentid="1370967"}
        trBIN.Unsigned = False
```

``` {#p35371612 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35371613 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371614 .preformatted-small fragmentid="1370968"}
'set The Columns property
```

``` {#p35371615 .preformatted-small fragmentid="1370969"}
If IsNumeric(txtColumns) Then trBIN.Columns = CLng(txtColumns.Text)
```

``` {#p35371616 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371617 .preformatted-small fragmentid="1370970"}
'set The Rows property
```

``` {#p35371618 .preformatted-small fragmentid="1370971"}
If IsNumeric(txtRows) Then trBIN.Rows = CLng(txtColumns.Text)
```

``` {#p35371619 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371620 .preformatted-small fragmentid="1370972"}
'set The header size property
```

``` {#p35371621 .preformatted-small fragmentid="1370973"}
If IsNumeric(txtHeader) Then trBIN.HeaderSize = CLng(txtHeader.Text)
```

``` {#p35371622 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371623 .preformatted-small fragmentid="1370974"}
'set The post line trim property
```

``` {#p35371624 .preformatted-small fragmentid="1370975"}
If IsNumeric(txtLinePosttrim) Then trBIN.LinePostTrim = CLng(txtLinePosttrim.Text)
```

``` {#p35371625 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371626 .preformatted-small fragmentid="1370976"}
'set The pre line trim property
```

``` {#p35371627 .preformatted-small fragmentid="1370977"}
If IsNumeric(txtLinePretrim) Then trBIN.LinePreTrim = CLng(txtLinePretrim.Text)
```

``` {#p35371628 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371629 .preformatted-small fragmentid="1370978"}
'set The decimals property
```

``` {#p35371630 .preformatted-small fragmentid="1370979"}
'If the value type = mfFloat then set the decimal property
```

``` {#p35371631 .preformatted-small fragmentid="1370980"}
If trBIN.ValueType = mfFloat Then
```

``` {#p35371632 .preformatted-small fragmentid="1370981"}
    trBIN.Decimals = CInt(cboDecimals.Text)
```

``` {#p35371633 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35371634 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371635 .preformatted-small fragmentid="1370982"}
'set The Bytes per Datum property
```

``` {#p35371636 .preformatted-small fragmentid="1370960"}
Select Case cboSize.ListIndex
```

``` {#p35371637 .preformatted-small fragmentid="1370983"}
    Case 0 Or 1
```

``` {#p35371638 .preformatted-small fragmentid="1370984"}
'User selected 1 Byte (Fixed) or 1 Byte (Unsigned Fixed)
```

``` {#p35371639 .preformatted-small fragmentid="1370985"}
        trBIN.BytesPerDatum = CInt(1)  
```

``` {#p35371640 .preformatted-small fragmentid="1370986"}
    Case 2 Or 3
```

``` {#p35371641 .preformatted-small fragmentid="1370987"}
'User selected 2 Bytes (Fixed) or 2 Bytes (Unsigned Fixed)
```

``` {#p35371642 .preformatted-small fragmentid="1370988"}
        trBIN.BytesPerDatum = CInt(2)  
```

``` {#p35371643 .preformatted-small fragmentid="1370989"}
    Case 4 Or 5
```

``` {#p35371644 .preformatted-small fragmentid="1370990"}
'User selected 4 Bytes (Fixed) or 4 Bytes (Floating)
```

``` {#p35371645 .preformatted-small fragmentid="1370991"}
        trBIN.BytesPerDatum = CInt(4)  
```

``` {#p35371646 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35371647 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371648 .preformatted-small fragmentid="1370992"}
'set The line skip property
```

``` {#p35371649 .preformatted-small fragmentid="1370993"}
If IsNumeric(txtLineSkip) Then trBIN.LineSkip = CLng(txtLineSkip.Text)
```

``` {#p35371650 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35371651 .preformatted-small fragmentid="1370994"}
'run the translator operation
```

``` {#p35371652 .preformatted-small fragmentid="1370995"}
trBIN.ImportMap
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
