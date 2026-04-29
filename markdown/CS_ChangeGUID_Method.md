# ChangeGUID Method

### Description

The **ChangeGUID** method assigns a new unique identifier to the
**CoordSystem** object. The number is automatically generated and can be
returned with the [**Guid**](CS_GUID_Property.htm) property.

### Syntax

object.**ChangeGUID**

### Elements

**object**

Required. The **CoordSystem** object.

### Remarks

The **ChangeGUID** method must be used to generate a new GUID for the
coordinate system if the coordinate system is modified. This uniquely
identifies this coordinate system and distinguishes it from the previous
definition.
