# CSTransformLink Constants

### Description

The **CSTransformLinkConstants** enumeration is used with the
**Links.Add** method as the list of the types of links which may be
added to the collection, and with the **Link.Type** read-only property
as the list of the types of links from which the property value is
defined.

### Remarks

Because a **RefSpaceMgr** object usually exists contained within a
**CoordSystem** object, the ***cstlReferenceSpaceMgr*** type link is not
normally specified as the type for the **Links.Add** method when it is
invoked by Automation users.

**Constant Value Meaning**

*cstlCoordinateSystem* 0 **CoordSystem** object

***cstlReferenceSpaceMgr*** 1 **RefSpaceMgr** object

***cstlDatumTransformation*** 2 **DatumTransformation** object

***cstlLeastSquares*** 3 **LeastSquares** object
