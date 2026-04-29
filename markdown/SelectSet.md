# SelectSet Object

           

Description

A SelectSet object is a temporary grouping of one or more selected
objects.  Objects are typically added to a select set in preparation for
a global action.  For example, instead of scaling objects one at a time,
graphic objects may be added to a select set, and then a scale factor
may be applied to the entire select set.

When selecting multiple objects at the same time, they are added to a
SelectSet object.  When elements are included in a SelectSet object,
they can be cut, copied, pasted, or grouped as several elements
together.  A SelectSet object can be created through the GUI and by
using OLE Automation.

To put elements in a SelectSet object, first access a Document
object.  By accessing a Document object, the members of the SelectSet
object are associated with the active Sheet object for that Document
object.  Add elements to the SelectSet object by using the Add method.

After adding elements to the SelectSet object, manipulate the elements
as if they were one element.  For example, use the Cut and Copy methods
to put all of the elements on the clipboard.  The Item method can be
used to iterate through the elements in the SelectSet object.

Remarks

If enumerating objects in the select set produces an error, it can be
related to custom code that includes a For Each loop. If an error
occurs, use the following example instead:

For i = 1\
. . .\
oSelectSet.Count
