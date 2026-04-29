# TextJustification Property

### Description

The **TextJustification** property specifies one of three types of
justification for multi-line text. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is Standard, and
the default value is *gmgroTextJustificationLeft*.

### DataType

Long

### Remarks

The justification types are as follows:

- *gmgroTextJustificationLeft* = 1 - Left justified.
- *gmgroTextJustificationCenter* = 2 - Center justified.
- *gmgroTextJustificationRight* = 3 - Right justified.

Note that justification is ignored for text geometry which contains rich
text.

This property is supported when used for either 2D or 3D styles.
