# Position Property

### Description

The **Position** property defines the location(s) along the line for
placing a point. The **Position** property is a bit mask that can be
or-ed to get a combination of all items. The Behavior Type is Constant
or Dynamic, the Node Location is Leaf node, the Animation is Standard,
and the default value is *gmgroPositionRepeatWithSpacing*.

### DataType

Long

### Remarks

The possible values for this property are as follows:

- *gmgroPositionAtStart* = 0x01
- *gmgroPositionAtEnd* = 0x02
- *gmgroPositionAtCenter* = 0x04
- *gmgroPositionAtInteriorVertex* = 0x08
- *gmgroPositionRepeatWithSpacing* = 0x010

The first four properties are fixed placement options. The last item is
a dynamic placement option. The priority of placement is listed below,
where the first item has the highest priority and the last item has the
least priority.

- *gmgroPositionAtStart*
- *gmgroPositionAtEnd*
- *gmgroPositionAtInteriorVertex*
- *gmgroPositionAtCenter*
- *gmgroPositionRepeatWithSpacing*

Symbols positioned with *gmgroPositionRepeatWithSpacing* are allowed to
overlap with one another. Apart from this, symbols are not allowed to
overlap with one another. In this case, the overlapping symbols are
filtered out based on priority.

For 3D styles, this property is not supported and will be ignored.
