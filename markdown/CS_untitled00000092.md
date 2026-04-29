# CSLongitudeNormalization Constants

### Description

The **CSLongitudeNormalizationConstants** enumeration is used with the
**CoordSystem.LonNormStorageOpt** property as the list of options
available for specifying the longitude normalization used with storage
coordinates which are tied to the geographic reference space.

**Constant Value Meaning**

*cslnZeroTo360LeftInclude* 0 Longitude values are normalized to fall
within the range 0 degrees to + 360 degrees. The value 0 degrees is
included in the acceptable interval and requires no normalization. The
value + 360 degrees is excluded from the acceptable interval and is
normalized, resulting in the value 0 degrees.

***cslnZeroTo360BothInclude*** 1 Longitude values are normalized to fall
within the range 0 degrees to + 360 degrees. The values 0 degrees and +
360 degrees are both included in the acceptable interval and require no
normalization.

***cslnMinus180ToPlus180LeftInclude*** 2 Longitude values are normalized
to fall within the range -180 degrees to + 180 degrees. The value - 180
degrees is included in the acceptable interval and requires no
normalization. The value + 180 degrees is excluded from the acceptable
interval and is normalized, resulting in the value - 180 degrees.

***cslnMinus180ToPlus180BothInclude*** 3 Longitude values are normalized
to fall within the range -180 degrees to + 180 degrees. The values - 180
degrees and + 180 degrees are both included in the acceptable interval
and require no normalization.

***cslnMinus360To0RightInclude*** 4 Longitude values are normalized to
fall within the range - 360 degrees to 0 degrees. The value 0 degrees is
included in the acceptable interval and requires no normalization. The
value - 360 degrees is excluded from the acceptable interval and is
normalized, resulting in the value 0 degrees.

***cslnMinus360To0BothInclude*** 5 Longitude values are normalized to
fall within the range - 360 degrees to 0 degrees. The values - 360
degrees and 0 degrees are both included in the acceptable interval and
require no normalization.

***cslnNoLongitudeNormalization*** 6 No normalization of longitude
values occurs.
