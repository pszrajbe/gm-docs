# StoreDefaults Method

### Description

The **StoreDefaults** method saves the settings from the control\'s GUI
as session preferences. The preferences will be reset onto the GUI via
the **RestoreDefaults** method if the control is activated later in the
session.

### Syntax

object.**StoreDefaults(*bstrRootPreference, objPreferenceSet*)**

### Elements

**object**

Required. The **GDefinitionControl** interface.

**bstrRootPreference**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: Must be a unique string which will be prepended to
each session preference that is stored.

**objPreferenceSet**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A **PreferenceSet** object.
