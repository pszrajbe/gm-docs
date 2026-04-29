# Order Property

### Description

The **Order** property sets or gets the reading order of the text string
for the geometry object.

### Syntax

object.**Order**

### Elements

**object**

Required. The **TextPointGeometry** object.

### DataType

Read-write Integer

### Remarks

This property may have one of the following values:

- *gptReadingOrderUndefined* (0) -- The reading order of the text is not
  defined. The reading order is determined by the application. For
  GeoMedia products, this means the reading order used through version
  6.1.7 of the GeoMedia desktop core products, which is as follows: If
  the text has attributes that require complex script processing, the
  reading order is set to right-to-left. (Some examples of the
  attributes are bidirectional rendering, contextual shaping and
  combining characters.) Otherwise, the reading order is set to
  left-to-right.
- *gptReadingOrderLTR* (1) -- The reading order is left-to-right. Most
  languages use this order. With this order, the subtexts are laid out
  from left to right.
- *gptReadingOrderRTL* (2) -- The reading order is right-to-left. Some
  languages (for example, Arabic and Hebrew) use this order. With this
  order, the subtexts are laid out from right to left.
