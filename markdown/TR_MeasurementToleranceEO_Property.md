# MeasurementTolerance Property

### Description

The **MeasurementTolerance** property gets or sets the measurement
tolerance value. The value must be specified in the units specified by
the **MeasurementToleranceUnit** property. It is a required property.

### Syntax

object.**MeasurementTolerance**

### Elements

**object**

Required. The **LRSEventOccurrencePipe** object.

### DataType

Read-Write Double

### Remarks

The tolerance value is used as follows:

For point events: If two point events lie within the tolerance value
from each other, they are considered to be multiple occurrences.

For linear events: If two linear events overlap and the length of the
overlap is more than the tolerance value, they are considered to be
multiple occurrences.

See the [Role of Measurement Tolerance in Calculating Occurrence
Values](TR_meas_tol.htm) topic for more information on how the
measurement tolerance value is used in calculating the occurrence
values.
