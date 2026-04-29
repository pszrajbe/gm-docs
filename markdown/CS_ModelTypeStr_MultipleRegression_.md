[]{#16cc9770}

# ModelTypeStr (MultipleRegression) Property

### Description

The **ModelTypeStr** property sets the multiple regression model used by
the **MultipleRegression** object by specifying a character string from
a standard list of model character string names. This multiple
regression model defines a set of predefined coefficients in a
polynomial transformation between geodetic coordinates on a given local
datum and geodetic coordinates on WGS84 datum. This property also
returns the character string for the currently assigned multiple
regression model.

If using the **ModelTypeStr** property to set the multiple regression
model, the string assigned to this property must be an alpha-numeric
character string that matches one of those within the
**MultRegressionModelTypeStrings** collection.

### Syntax

object.**ModelTypeStr**

### Elements

**object**

Required. The **MultipleRegression** object.

### DataType

Read-write String

### Remarks
