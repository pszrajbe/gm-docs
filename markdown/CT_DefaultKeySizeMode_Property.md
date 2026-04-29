# DefaultKeySizeMode Property

### Description

The **DefaultKeySizeMode** property indicates the key size mode when the
point or text styles have their keys rendered.

### Syntax

object.**DefaultKeySizeMode**

### Elements

**object**

Required. The **GMLegendView** control.

### DataType

Read-Write *LegendKeySizeModeConstants*

### Remarks

The available values are:

- *gmlcFixedKeySize* -- 0
- *gmlcVariableKeySize* -- 1

The *gmlcFixedKeySize* mode indicates the point and text styles have
their keys rendered to fit the key size. The *gmlcVariableKeySize* mode
indicates the key size can grow, if necessary, to fit the keys of the
point and text styles. The default value of this property is
*gmlcFixedKeySize*.
