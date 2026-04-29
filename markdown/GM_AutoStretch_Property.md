# AutoStretch Property

### Description

The **AutoStretch** property specifies whether the dockable control
window (and its wrappered control) should be stretched to match the
height and width of the MDI client area. When this property is set to
**True**, the ActiveX control and possibly the client code that is
listening to events must be prepared to handle the resize event. Default
is **False**.

### Syntax

object.**AutoStretch**

### Elements

**object**

Required. The **DockableControl** object.

### DataType

Read-Write Boolean

### Remarks

This property has no effect unless the **Resizable** property is set to
**True**. This property also does not apply to undocked dockable control
windows.
