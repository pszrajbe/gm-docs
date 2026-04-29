# Append Method

### Description

The **Append** method appends an existing **AnimationProperty** object
to the collection.

### Syntax

object.**Append(*pAnimationProperty, vIndex*)**

### Elements

**object**

Required. The **AnimationProperties** object.

**pAnimationProperty**

***I/O***: Input ***R/O***: Required ***DataType***:
**AnimationProperty**\
***Description***:

**vIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***:

### Return Value

***DataType***: Nothing\
***Description***:

### Remarks

The **AnimationProperty** object is appended to the collection before
the index value is given. If the index value is one greater than the
index of the last item in the collection, or the index is not provided,
the item is appended to the end of the collection. The
**AnimationProperty** can be added into one collection only; it cannot
be added twice into the same collection. The **Name** property of the
**AnimationProperty** must be unique within the collection. If no
**Name** is provided, a name is generated for it called "AnimationN"
where "N" is a number that makes the string unique within the
collection.
