# DefaultKeySize Property

### Description

The **DefaultKeySize** property specifies the default size for all
legend entry keys. The size is applied to the height of the key and the
width is scaled appropriately.

### Syntax

object.**DefaultKeySize**

### Elements

**object**

Required. The **GMLegendView** control.

### DataType

Read-Write Long

### Remarks

Setting the **DefaultKeySize** applies to the key sizes of all legend
entries. You can override the default by setting the key size on the
individual legend entries.

There are three values that are reserved for default small, medium and
large key sizes, separately:

- *gmlcKeySizeSmall* (0) : key width = 20, key height = 15
- *gmlcKeySizeMedium* (1) : key width = 32, key height = 24
- *gmlcKeySizeLarge* (2) : key width = 48, key height = 36

A value other than the above three will be applied to the key height.
The Key width is set automatically at an aspect ratio of 4:3. For
example, a value of 75 indicates that the key height is 75 and the key
width is 100.

The default value of this property is *gmlcKeySizeSmall* (0). The unit
used for this value is pixels. Note that the default key size does not
apply to point type features. For point type features, the size of the
key is calculated.
