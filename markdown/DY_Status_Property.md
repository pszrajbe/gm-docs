# Status Property

### Description

The **Status** property provides an indicator of the current runtime
status of the legend entry.

### Syntax

object.**Status**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write Long

### Remarks

The possible **Status** values are as follows:

*gmlEntryDataLoaded* - 1 - The data is loaded and the entry can be
displayed.\

*gmlEntryDataNotLoaded* - 2 - The data has not been loaded.\

*gmlEntryRecordsetClosed* - 3 - The recordset is closed.\

*gmlEntryInvalid* - 4 - Something about the entry is invalid.\

*gmlEntryValid* - 5 - The entry has been validated.\

*gmlEntryInterrupted* - 6 - The entry was interrupted while loading.
