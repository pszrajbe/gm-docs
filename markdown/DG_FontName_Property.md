# FontName Property

### Description

The **FontName** property specifies the name of the font when exporting
text features. This value, along with **TextStyleName**, is used for
creating the style symbol table record in the output file. If this
property is not set, the service object uses default *TXT.SHX* as the
**FontName**.

### Syntax

object.**FontName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Write String

### Remarks

The default value is TXT.SHX.
