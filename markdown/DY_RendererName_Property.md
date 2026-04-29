# RendererName Property

### Description

The **RendererName** property specifies a name to be used to find the
appropriate custom renderer object. The name is used as a look-up value
into the registry to find the appropriate ProgID of the custom renderer.
The Behavior Type is Constant, the Node Location is Leaf node, the
Animation is none, and the default value is empty. This property is used
by RenderView.

### DataType

String

### Remarks

It defines the alias name for the custom renderer that is used for
rendering styles. The predefined list of renderer names is as follows:

- *gmgroRendererNameSymbol* = \"Symbol\"\
- *gmgroRendererNamePicture* = \"Picture\"\
- *gmgroRendererNameText* = \"Text\"\
- *gmgroRendererNameSimpleLine* = \"SimpleLine\"\
- *gmgroRendererNameDashLine* = \"DashLine\"\
- *gmgroRendererNamePatternLine* = \"PatternLine\"\
- *gmgroRendererNameSimpleFill* = \"SimpleFill\"\
- *gmgroRendererNamePatternFill* = \"PatternFill\"\
- *gmgroRendererNameHatchFill* = \"HatchFill\"\
- *gmgroRendererNameImage* = \"Image\"

If a custom renderer is not supplied, the GRO system defaults to its
basic custom renderer.

This property is supported when used for either 2D or 3D styles.
