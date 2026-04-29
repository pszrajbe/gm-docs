# RestoreDefaults Method

### Description

The **RestoreDefaults** method reads the *objPreferenceSet* parameter
for any previous session preferences and sets these preferences onto the
GUI.

### Syntax

object.**RestoreDefaults(*bstrRootPreference, objPreferenceSet*)**

### Elements

**object**

Required. The **GDefinitionControl** interface.

**bstrRootPreference**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: Must be a unique string which will be prepended to
each session preference that is stored. The string should match the
prefix argument that was used in the **StoreDefaults** method.

**objPreferenceSet**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A **PreferenceSet** object.
