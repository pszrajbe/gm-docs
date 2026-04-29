# Sheets Object

           

Description

The Sheets object is a collection of all the Sheet objects in a Document
object.  A Sheet object can be considered a piece of paper on which is
displayed graphic data.  Sheet objects group related elements into a
single document to easily switch between them.

Sheets are not to be considered as levels.  However, multiple sheets can
be selected in a view and then seen transparently.  Only one sheet at a
time can be active and only the graphics on the active sheet can be
edited.

Adding a Document object automatically creates a new Sheet
object.  Access this new Sheet object by using the ActiveSheet property
of the Document or SheetWindow objects.  Also to add a new Sheet object,
use the Add method on the Sheets collection.
