# CollectionIndex Property

### Description

The **CollectionIndex** property specifies a value that indicates which
item in the collection to use. The Behavior Type is Constant or Dynamic,
the Node Location is Collection node, the Animation is Standard and
Ramped, and the default value is 0. This property is used for
Collections.

### DataType

Long

### Remarks

The value of the collection index must be 0 to *Collection Count - 1*.
This property is only used when the **CollectionRenderOrder** property
is set to *gmgroCollectionRenderByIndex*.

For 3D styles, this property is not supported and will be ignored.
