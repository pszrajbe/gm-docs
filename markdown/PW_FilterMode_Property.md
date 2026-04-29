# FilterMode Property

.

### Description

The **FilterMode** property sets or gets the mode of filtering that will
be done within the pipe. There are three possible modes: filtering out
those that fail, filtering out those that pass, and no filtering.

The available constants are:

- gmfvfmInvalidFeatures\
- gmfvfmValidFeatures\
- gmfvfmAllFeatures\

### Syntax

object.**FilterMode**

### Elements

**object**

Required. The **FeatureValidationPipe** object.

### DataType

Read-Write enumerate type FeatureValidationFilterModeConstants

### Remarks

This property is not required and defaults to gmfvfmInvalidFeatures.
