# Locatable Property

### Description

The **Locatable** property dictates whether or not the rendering of this
style means that it is locatable. The Behavior Type is Constant and
Dynamic, the Node Location is Any node, the Animation is none, and the
default value is True. This property is used by RenderView.

### DataType

Boolean

### Remarks

If the **Locatable** property is set to True on a branch, all items
underneath the branch are locatable unless overridden by the sub style
definition. If the **Locatable** property is set to False on the branch,
no item underneath the branch is locatable. Note that the **Locatable**
property is also influenced by the **Displayable** property. If the
object is not displayed, it is also not locatable.

For 3D styles, this property is not supported and will be ignored.
