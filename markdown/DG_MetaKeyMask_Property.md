# MetaKeyMask Property

### Description

The **MetaKeyMask** property allows simulation of "shift keys" or
"metakeys" on a keyboard (SHIFT, CTRL and ALT). The property value
specifies which of these keys are to be applied to the event. The values
used are compatible with VB. Any combination (by logical OR) from the
following is allowed: *vbShiftMask* = 1, *vbCtrlMask* = 2, *vbAltMask* =
4. A zero value implies no "shift key" to be applied. The valid range is
(0-7) inclusive. The default value is zero.

### Syntax

object.**MetaKeyMask**

### Elements

**object**

Required. The **GMDigitizingTabletInterface** object.

### DataType

Read-Write Long

### Remarks

If one of these keys on the keyboard is also pressed at the same time
that this property is set, the resulting metakey flag (which the object
sends to events and to the map) is the combination (logical OR) of the
pressed key and the **MetaKeyMask** property.
