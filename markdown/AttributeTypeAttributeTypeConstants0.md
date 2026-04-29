# AttributeType Property

::: {align="left"}
  --
  --
:::

Description

This property returns the type of the Attribute object.  The type is
defined according to one of the valid enumerated values.

 

Syntax

[object]{.variable}.[AttributeType]{.label}

Remarks

The Type parameter of the Add method for the AttributeSet object
specifies the value for the AttributeType property.  It cannot be
defined as an array by specifying only igAttrTypeArray.  It must be
concatenated with one of the other AttributeTypeConstants.

The following sample creates, sets, and retrieves an array on an
attribute:

\'//////////////////////////////////////////////////////////////////\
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
Set ojbAttribute = objAttributeSet.Add(\"Byte Array Attribute\",
igAttrTypeByte + igAttrTypeArray)\
objAttribute.SetArrayValue byteArray\
\
If objAttribute.ValueIsArray Then\
    objAttribute.GetArrayValue byteArray2\
    For ii = LBound(byteArray2) To UBound(byteArray2)\
        Debug.Print byteArray2(ii)\
    Next\
End If
