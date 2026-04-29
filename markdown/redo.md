##### Redo Method (MFUndoList - Keigan Grid) {#t381857 .heading5}

The Redo method re-does the most recently undone raster map action,
changing the raster map accordingly.

Each time the Redo method is called, the \"redone\" action is no longer
available for redoing and instead is added to the list of actions that
are available for undoing. When some other raster map command is
accomplished, the list of redoable actions is emptied, and the command
(if it is an action that changes the raster map) is added to the list of
actions that can be undone.

## Syntax {#p35260032 .heading2 fragmentid="5002"}

`object.Redo`{.monospace}

## Elements {#p35260034 .heading2 fragmentid="321635"}

*object*

Required. The
[MFUndoList](mfmapviewlibrary.htm "MFMapView Library Overview (Keigan Grid)"){#h383507
.jumptemplate target="_self"} object.

## Remarks {#p35260037 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
