# MinimumMatchScore Property

### Description

The **MinimumMatchScore** property is used to set the match status
criteria.

### Syntax

object.**MinimumMatchScore**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write Double

### Remarks

Setting the **MinimumMatchScore** property is optional. The default
value is 100.

Addresses with a match score more than or equal to the \'minimum match
score\' are true matches. Addresses with the match score less than or
equal to the \'minimum candidate score\' are non-matches.
