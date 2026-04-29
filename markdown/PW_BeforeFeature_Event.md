# BeforeFeature Event

### Description

The **BeforeFeature** event is raised to indicate that a new feature is
about to be digitized.

### Syntax

object\_**BeforeFeature(*Cancel*)**

### Elements

**object**

Required. The **CustomInsertFeatureAdvisor** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** This argument is set by the event handler to indicate
whether or not to cancel the operation\'s beginning of a feature. If
True, the operation terminates itself.

### Remarks
