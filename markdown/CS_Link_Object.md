# Link Object

### Description

The **Link** object is an individual link in the transformation path.
The link object can be a coordinate system, datum transformation, or
least-squares transformation.

### Remarks

A **Link** object is created through the
[**Links.Add**](CS_Add_Method00000001.htm) method. This method also
specifies the link type. Use the **TransLinks**.**Append** to include
the **Link** object in the transformation path. An
**AltCoordSystemPath** object creates and deletes **Link** objects and
manages their persistence through its **Links** collection. An
**AltCoordSystemPath** object manages its transformation path using its
**TransLinks** collection. **Link** objects appended to an
**AltCoordSystemPath**'s **TransLinks** collection must belong to its
**Links** collection.
