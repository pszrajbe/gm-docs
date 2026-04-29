# ModelForwardInputUnitID Property

### Description

The **ModelForwardInputUnitID** property specifies the forward input
unit for the **SecondDegreePolynomial** object. When parameters for a
particular 2nd Degree Polynomial datum transformation are published,
they define a transformation between projection coordinates which are in
a particular units. The **ModelForwardInputUnitID** specifies the units
for the projection coordinates of the input system. When the datum
transformation model is set to the 2nd Degree Polynomial model, the
**TransformPoint(s)** method requires the input and output point types
to be *cspENU*, *cspENO*, *cspENG* (projection coordinates) in meters.
During **TransformPoint(s)**, these points will be converted from meters
to this input unit before the 2nd Degree polynomial is applied.

### Syntax

object.**ModelForwardInputUnitID**

### Elements

**object**

Required. The **SecondDegreePolynomial** object.

### DataType

Read-write Long

### Remarks
