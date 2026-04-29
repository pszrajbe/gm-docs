# Distance Property

### Description

The **Distance** property sets or gets the search distance.

### Syntax

object.**Distance**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-Write Double

### Remarks

By default this value is zero. If the value is greater than zero and the
*WithinDistance* operator has been selected, then the spatial
relationship is evaluated as if the geometries of the InputRecordset
were bufferzoned at the distance given. This value cannot be less than
zero.

The **Distance** value must use the same units of measure as the
geometry\'s coordinate system and is assumed to be a \"True\" distance,
rather than a \"Projected\" distance. The bufferzones are generated in
an equidistant projection with the projection origin set to the centroid
of the MBR of the geometry in order to minimize distortion of the
bufferzones.
