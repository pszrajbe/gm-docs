# Symbol2d Object

           

Description

The Symbol2d object defines the symbol properties of the source
document.  When placed in a 2-dimensional Document object, the source
document is represented as a Symbol2d object.  

Documents containing graphic elements can be placed into another
document with a specific scale, position, and orientation.  The Document
object containing the graphical elements is known as the source
document.  The Document object in which the source is placed is referred
to as the container document.  The relationship between the source
document and the Symbol2d object follows standard OLE specifications and
is defined by the insertion type.

The Symbol2d object extends functionality of the following:

   - Common graphic manipulations such as move or copy.

   - The storage and the manipulation of the transformation matrix
between the source document and the Symbol2d object.

   - The management of OLE attachment between the symbol and the source
document.

   - The extraction of properties that are stored on the source document
(SymbolProperties object) and the local override of values.

   - Placing a symbol from any source document that is implemented as an
OLE object.

   - Manipulating a symbol as any other objects and elements in a
drawing by editing its properties, symbology, or using element
manipulation commands such as Move, Copy, or Scale.  When manipulated,
the symbol is treated as a single element.

   - The document by allowing management of a set of symbol properties
by accessing the SymbolProperties object.  This object is attached to
the document, and it is accessible by way of the SymbolProperties
property on the Document object.  The symbol properties Automation
allows addition or removal of an attribute from the Symbol attributes
set.

A symbol has access to the symbol properties of its source
document.  These properties are referred to as user properties for the
symbol.  The symbol Automation allows the return of values that are
associated with a given property and then modifies this value.  In this
case, a new value is stored by the symbol in the container document, and
only the symbol is affected.  In other words, a symbol cannot change the
symbol properties of its source document (except by editing its
source).  It can only override its own values.

To be placed as a symbol, the source document must support the OLE
object interface.  A symbol can represent only one source document at a
time.  Valid OLE insertion types for the Symbol2d object are defined by
the OLEInsertionTypeConstant values.

Remarks

For placed symbols -

To turn off any applied overrides on placed symbols, use the linear
style type \"As Drawn\" and set it for the symbol. This style allows the
placed symbol to appear as it would in the symbol source document.

For more information on using the \"As Drawn\" style, see the Import
method.
