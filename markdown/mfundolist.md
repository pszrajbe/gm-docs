### MFUndoList Object (Keigan Grid) {#t381854 .heading3}

The MFUndoList object is a collection of
[MFUndoItem](mfundoitem.htm "MFUndoItem Object (Keigan Grid)"){#h384671
.jumptemplate target="_self"} objects associated with a raster map. This
collection provides a history of actions that have changed the raster
map and that can be undone. The collection is ordered according to
occurence, with each action added to the end of the list in the order it
occurs.

When the Undo method is called, the action defined by the MFUndoItem
most recently added to the collection is undone. The raster map returns
to the state it was in before that action took place, and the \"undone\"
action becomes available to be redone.

## Properties {#p35259945 .heading2 fragmentid="900"}

- [[CanRedo](canredo.htm "CanRedo Property (MFUndoList - Keigan Grid)"){#h384850
  .jumptemplate target="_self"}]{#p35259946}
- [[CanUndo](canundo.htm "CanUndo Property (MFUndoList - Keigan Grid)"){#h384851
  .jumptemplate target="_self"}]{#p35259947}
- [[Depth](depth_kg_mfmapviewlib_mfundolistobject_p.htm "Depth Property (MFUndoList - Keigan Grid)"){#h384852
  .jumptemplate target="_self"}]{#p35259948}
- [[RedoCount](redocount.htm "RedoCount Property (MFUndoList - Keigan Grid)"){#h384853
  .jumptemplate target="_self"}]{#p35259949}
- [[RedoItem](redoitem.htm "RedoItem Property (MFUndoList - Keigan Grid)"){#h384854
  .jumptemplate target="_self"}]{#p35259950}
- [[UndoCount](undocount.htm "UndoCount Property (MFUndoList - Keigan Grid)"){#h384855
  .jumptemplate target="_self"}]{#p35259951}
- [[UndoItem](undoitem.htm "UndoItem Property (MFUndoList - Keigan Grid)"){#h384856
  .jumptemplate target="_self"}]{#p35259952}

The properties of the MFUndoList object provide the following
information and controls:

- [Flags indicating whether the collection includes one or more actions
  can either be undone or redone.]{#p35259954}
- [The total number of items in the undo list.]{#p35259955}
- [A count of the commands or actions that can be redone.]{#p35259956}
- [An index to a specific \"redoable\" command.]{#p35259957}
- [A count of the commands or actions that can be undone.]{#p35259958}
- [An index to a specific \"undoable\" command.]{#p35259959}

## Methods {#p35259960 .heading2 fragmentid="58763"}

- [[Flush](flush.htm "Flush Method (MFUndoList - Keigan Grid)"){#h384857
  .jumptemplate target="_self"}]{#p35259961}
- [[Redo](redo.htm "Redo Method (MFUndoList - Keigan Grid)"){#h384858
  .jumptemplate target="_self"}]{#p35259962}
- [[Undo](undo.htm "Undo Method (MFUndoList - Keigan Grid)"){#h384859
  .jumptemplate target="_self"}]{#p35259963}

The methods of the MFUndoList object provide the following information
and controls:

- [Clear the list.]{#p35259965}
- [Redo the most recently undone action, and make it available for
  un-doing.]{#p35259966}
- [Undo the action most recently added to the list, and make it
  available for re-doing.]{#p35259967}

## Remarks {#p35259968 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
