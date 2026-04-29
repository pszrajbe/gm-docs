# GetArrayValue Method

::: {align="left"}
  --
  --
:::

Description

The GetArrayValue method returns the array value of the Attribute
object.

The AttributeType property of the Attribute object cannot be defined as
an array by specifying only igAttrTypeArray.  It must be concatenated
with one of the other AttributeTypeConstants.

 

Note: The Attribute object does not support String arrays.  Arrays of
type String cannot be stored in the attribute definition, such as
igAttrTypeArrary + igAttrTypeString.  All other data types that are used
in regular attributes are valid

Syntax

[object]{.variable}.[GetArrayValue*(ArrayValue)*]{.label}

  ------------ ----------- ------------------------------------------------------------------------------------------
  Parameter    Data Type   Description
  ArrayValue   VARIANT     Required. This parameter defines the array value (AttributeType value) that is returned.
  ------------ ----------- ------------------------------------------------------------------------------------------

Remarks

Array value functionality is only accessible programmatically, not
through the GUI.

The following is example creates, sets, and retrieves an array on an
attribute:

\'//////////////////////////////////////////////////////////////////////////\
Dim byteArray(1 To 5) As Byte\
Dim byteArray2() As Byte\
Dim ii As Long\
\
byteArray(1) = 255\
byteArray(2) = 0\
byteArray(3) = 5\
byteArray(4) = 2\
byteArray(5) = 128\
\
Set objAttribute = objAttributeSet.Add(\"Byte Array Attribute\",
igAttrTypeByte + igAttrTypeArray)\
\
objAttribute.SetArrayValue byteArray\
\
If objAttribute.ValueIsArray Then\
    objAttribute.GetArrayValue byteArray2\
    For ii = LBound(byteArray2) To UBound(byteArray2)\
        Debug.Print byteArray2(ii)\
    Next\
End If
