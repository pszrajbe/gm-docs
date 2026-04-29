# Options Property

### Description

The **Options** property specifies the inclusion or exclusion of certain
format options in the exported record.

### Syntax

object.**Options**

### Elements

**object**

Required. The **ExportCatalogRecordService** object.

### DataType

Read-Write short (Bitmask)

### Remarks

Required to set user\'s choice about the contents of the exported
catalog record. The following are the possible mask values. They can be
or-ed ( \| ) to select the sections.

- *gmccOptionsRollUp* = 1 specifies whether or not the empty fields of
  the catalog record are to be present in the exported record.
- *gmccOptionsBiologicalProfile* = 2 specifies whether or not the
  biological data profile is to be included in the exported record.
- *gmccOptionsMap* = 4 specifies whether or not the image of the
  associated dataset is to be displayed in the exported record.
