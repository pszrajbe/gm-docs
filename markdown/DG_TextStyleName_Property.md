# TextStyleName Property

### Description

The **TextStyleName** property specifies the text style to be used when
exporting text features. All of the text features being exported are
assigned the same **TextStyleName**. The **ExportToAutoCADService**
object uses the **TextStyleName** value along with the **FontName**
property value to create a style record for each **TextStyleName** and
populates the style symbol table of the output DXF/DWG file. If not set,
the service object uses STANDARD as the default **TextStyleName** and
*TXT.SHX* as the default font name for exporting text features.

### Syntax

object.**TextStyleName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Write String

### Remarks

The default value is STANDARD.
