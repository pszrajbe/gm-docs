# CollectionRenderOrder Property

### Description

The **CollectionRenderOrder** property specifies a value which
designates how a collection of style definitions is processed. The
Behavior Type is Constant, the Node Location is Collection node, the
Animation is none, and the default value is
*gmgroCollectionRenderByRecord*. This property is used for Collections.

### DataType

Long

### Remarks

The constant can be one of the following values:

- *gmgroCollectionRenderByRecord* = 1 - Renders one record at a time
  using all styles in the collection.
- *gmgroCollectionRenderByStyle* = 2 - Renders one style at a time going
  through all records in the recordset.
- *gmgroCollectionRenderByIndex* = 3 - Renders one record at a time
  using the designated style given by the **CollectionIndex** property.

If a *gmgroCollectionRenderByIndex* value is given, there must be an
index value property (**CollectionIndex**) specified. The
*gmgroCollectionRenderByStyle* setting can only be placed on the root
collection. It will be ignored by any other collection.

For 3D styles, this property is not supported and will be ignored.
However, when processing style collections for use as a 3D style, only
one style in the collection will be supported. The first style in the
collection will be used.
