# FolderPath Property

### Description

The **FolderPath** property specifies the full folder lineage for the
object.

### Syntax

object.**FolderPath**

### Elements

**object**

Required. The **Query** or **QueryFolder** object.

### DataType

Read-Only String

### Remarks

The string returned contains the names of all the ancestral query
folders, ordered left-to-right from highest to lowest, and separated by
the dot (.) character.

Examples:

- "Features"
- "Queries"
- "ReferenceFeatures"
- "SpatialFilters"
- "Categories.MyFirstLevelCategory.MySecondLevelCategory"
