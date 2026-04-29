# StartTime Property

### Description

The **StartTime** property dictates when the animation for a style
starts. The Behavior Type is Constant and Dynamic, the Node Location is
Root, the Animation is None, and the default value is Now (if it is not
set and is needed by the underlying process, the **StartTime** property
is automatically created and set to the current time). This property is
used by RenderView.

### DataType

Date/Time

### Remarks

The **StartTime** property is only used when animation exists;
otherwise, it is ignored. The **StartTime** applies to all animation
components within the feature being animated. The property can be
dynamic so that animation can have a fixed duration from the start time,
which can vary for each feature.

For 3D styles, this property is not supported and will be ignored.
