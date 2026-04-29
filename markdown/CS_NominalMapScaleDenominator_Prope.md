# NominalMapScaleDenominator Property

### Description

The **NominalMapScaleDenominator** property sets or gets a nominal map
scale for readouts and measurements. It specifies the nominal map scale
in terms of the denominator of its fractional representation. For
example, if the nominal map scale is 1:24000, also written as 1/24000,
then the nominal map scale denominator is 24000. The nominal map scale
allows the placement of text or symbology with specific reference to the
output map scale. The default value for the
**NominalMapScaleDenominator** property is 50,000.

### Syntax

object.**NominalMapScaleDenominator**

### Elements

**object**

Required. The **PaperSpace** object.

### DataType

Read-write Double

### Remarks

Changing the **NominalMapScaleDenominator** property changes changes the
X, Y, and Z scales within the projection-to-paper matrix. Changing the
projection-to-paper matrix may change the **NominalMapScaleDenominator**
property. Nominal map scale is a component of the **CoordSystem**
object's **StorageToPaperScale** property. Thus, changing the
**PaperSpace**'s **NominalMapScaleDenominator** property changes the
value reported by the **StorageToPaperScale** property of the
**CoordSystem** which contains the **PaperSpace**.
