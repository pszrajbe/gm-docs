# OverrideOptions Event

### Description

The **OverrideOptions** event is raised to specify the processing
options to be used by the operation in determining its update behavior
and to give the event handler the ability to override those processing
options.

### Syntax

object\_**OverrideOptions(*UpdateSnappedFeatureOptions*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**UpdateSnappedFeatureOptions**

***I/O:*** Output ***R/O:*** Required ***DataType:***
**UpdateSnappedFeatureOptions**\
***Description:*** The object that contains the processing options to be
used by the operation; modified by the event handler to override those
options with different settings.

### Remarks
