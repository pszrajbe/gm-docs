# ResolutionOperator Property

### Description

The **ResolutionOperator** property sets or gets the resolution
operator. This property is used to indicate how to resolve the ambiguous
case in which a detail feature can be aggregated to more than one input
feature.

### Syntax

object.**ResolutionOperator**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-Write Long

### Remarks

The following constants may be used for this property:

- gmroAll - 0 (default)
- gmroNone - 1
- gmroFirst - 2
- gmroLargest - 3
- gmroLargestOverlap - 4
- gmroNearest - 5

This property is not required.
