# TabsEnabled Property

### Description

The **TabsEnabled** property specifies the set of tabs displayed on the
control in the form of a bitmask. Individual tabs may be enabled or
disabled by using the GMDefCoordSystemTabUsageConstants (see below) to
set or clear the appropriate bit in the **TabsEnabled** property.

### Syntax

object.**TabsEnabled**

### Elements

**object**

Required. The **GMDefCoordSystemControl** object.

### DataType

Read/Write Long

### Remarks

The default value is set such that all tabs are displayed. Currently,
the decimal expression of this value is 63.

The GMDefCoordSystemTabUsageConstants module defines the constant values
used with the TabsEnabled property to identify which tabs should be
displayed, as follows:

- *gmdcsgmdcsGeneral* - 1
- *gmdcsStorageSpace* - 2
- *gmdcsProjectionSpace* - 4
- *gmdcsGeographicSpace* - 8
- *gmdcsPaperSpace* - 16
- *gmdcsUnitsAndFormats* - 32
