# MenuItemsDisableMask Property

### Description

The **MenuItemsDisableMask** property can be used to disable the
(right-click) menu items for all legend entries.

### Syntax

object.**MenuItemsDisableMask**

### Elements

**object**

Required. The **GMLegendView** control.

### DataType

Read-Write Long

### Remarks

This property is used to customize the menu items.

The bit value of 0 indicates no change to the *enabled* status of the
corresponding menu item. The bit value of 1, however, indicates always
disabling the corresponding menu item.

The following constants are delivered for the menu items:

- gmleMenuDisplayOn = 1
- gmleMenuDisplayOff = 2
- gmleMenuDisplayByScale = 4
- gmleMenuDisplay = 7 (gmleMenuDisplayOn/Off/ByScale)
- gmleMenuDisplayScaleRange = 8
- gmleMenuLocatableOn = 16
- gmleMenuLocatableOff = 32
- gmleMenuLocatable = 48 (gmleMenuLocatableOn/Off)
- gmleMenuAddSubtitle = 64
- gmleMenuHide = 128
- gmleMenuShowLegendEntries = 256
- gmleMenuLoadData = 512
- gmleMenuStyleProperties = 1024
- gmleMenuStyleScaling = 2048
- gmleMenuMapWindowTooltip = 4096
- gmleMenuCut = 8192
- gmleMenuCopy = 16384
- gmleMenuPaste = 32768
- gmleMenuNewGroup = 65536
- gmleMenuAdd = 131072
- gmleMenuDelete = 262144
- gmleMenuFitByLegendEntry = 524288
- gmleMenuLegendEntryProperties = 1048576
- gmleMenuFitLegend = 2097152
- gmleMenuProperties = 4194304

This mask in combination with the legend entry\'s
**MenuItemsDisableMask** works to influence the *disable* condition of
menu items. If the legend mask disables an entry, it cannot be enabled
by the legend entry mask.

If the property is not present, empty, or Null, the legacy rules apply.
If the property is set, it overrides the **ReadOnly** property.
