# Purpose Property

### Description

The **Purpose** property indicates how the legend entry is used. It
could be displayed in the map view only; it could be displayed in the
legend view only; or, it could be displayed in both.

### Syntax

object.**Purpose**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write LegendEntryPurposeConstants

### Remarks

The available constant values are:

- *gmlePurposeAll* - 3 - Item is displayed in the map view and in the
  legend view.
- *gmlePurposeGUI* - 2 - Item is displayed in the legend view only.
- *gmlePurposeRender* - 1 - Item is displayed in the map view only.
