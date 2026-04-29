##### ProgressIndicator Property (ZIRFL - Grid Analysis) {#t382919 .heading5}

The ProgressIndicator property allows the user to display the progress
of the image translation in the client-side graphical user interface by
providing a reference to a call back object.

## Syntax {#p35431070 .heading2 fragmentid="5002"}

*object.ProgressIndicator*

## Elements {#p35431072 .heading2 fragmentid="321635"}

*object*

Required. The
[ZIRFL](zirfl_object.htm "ZIRFL Object (Grid Analysis)"){#h386478
.jumptemplate target="_self"} object.

## DataType {#p35431075 .heading2 fragmentid="417352"}

MFProgressIndicator, read-write

## Remarks {#p35431077 .heading2 fragmentid="146480"}

The client object should inherit and implement IMFProgressIndicator to
make use of this functionality.  The implementation of this object
determines how and where to display the progress.  The property is not
required to be set to perform an import or export.

[]{#o388398}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
