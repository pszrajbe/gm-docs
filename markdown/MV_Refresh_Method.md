# Refresh Method

### Description

The **Refresh** method redraws the geometry displayed in a Map View.
Typically, this method is used to display changes resulting from
changing the display scale, zooming, recentering, and so forth.

### Syntax

object.**Refresh(*bRefreshAll*)**

### Elements

**object**

Required. The **GMMapview** object.

**bRefreshAll**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Boolean\
Description: If **True**, indicates that the entire mapview should be
redrawn. If **False**, only the areas affected by geometric or style
changes, additions, or deletions will be redrawn. If this argument is
omitted, it defaults to **False**.

### Remarks
