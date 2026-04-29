##### Undo Method (MFUndoList - Keigan Grid) {#t381858 .heading5}

The Undo method reverses the action defined by the
[MFUndoItem](mfundoitem.htm "MFUndoItem Object (Keigan Grid)"){#h384671
.jumptemplate target="_self"} most recently added to the collection. The
raster map is returned to the state it had prior to the action being
accomplished.

Each time the Undo method is called, the \"undone\" action is no longer
available for undoing and instead is available for redoing. The list of
redoable actions will continue to grow with each Undo until some other
raster map command is accomplished. When this happens, the list of
redoable actions is emptied, and the command (if it is an action that
changes the raster map) is added to the list of actions that can be
undone.

## Syntax {#p35260041 .heading2 fragmentid="5002"}

`object.Undo`{.monospace}

## Elements {#p35260043 .heading2 fragmentid="321635"}

*object*

Required. The
[MFUndoList](mfmapviewlibrary.htm "MFMapView Library Overview (Keigan Grid)"){#h383507
.jumptemplate target="_self"} object.

## Remarks {#p35260046 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
