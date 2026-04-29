# SnapShotWithMarginalia Method

### Description

The **SnapShotWithMarginalia** method causes the contents of the
specified MapView to be copied to the clipboard as both a bitmap and/or
an enhanced metafile, and optionally includes the specified marginalia
in the copy to the enhanced metafile.

### Syntax

object.**SnapShotWithMarginalia(*MapView, ScaleBar, NorthArrow,
LegendView*)**

### Elements

**object**

Required. The **ClipboardService** object.

**MapView**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: A dispatch pointer to the MapView object to be placed
on the clipboard.

**ScaleBar**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: A dispatch pointer to the ScaleBar object to be
placed on the clipboard.

**NorthArrow**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: A dispatch pointer to the NorthArrow object to be
placed on the clipboard.

**LegendView**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: A dispatch pointer to the LegendView object to be
placed on the clipboard.

### Remarks

The bitmap is the equivalent of a printscreen of the region that is
encompassed by the MapView. Everything visible in this region is copied.
If supplied, the marginalia parameters are ignored.

The enhanced metafile is a rendering of the objects to the clipboard.
Only the optional marginalia specified are included with the rendering
of the MapView.
