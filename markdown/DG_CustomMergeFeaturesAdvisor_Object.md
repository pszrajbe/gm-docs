# CustomMergeFeaturesAdvisor Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

The MergeFeatures Operation provides all the functionality of the
existing **MergeFeatures** command, which is to merge two or more
features from the same feature class. In addition, it also provides the
events that let the user customize specific behavior in various
locations through the use of the **CustomMergeFeaturesAdvisor** object.
The Merge Operation replicates the functionality of the
**MergeFeatures** command by only allowing the merging of features from
the same feature class.

This object is the mechanism through which an operation object of type
*MergeFeatures* communicates with a custom event handler object. This
object also implements the *CustomMergeFeaturesManager* interface, which
the operation object uses, mainly for raising events from this object to
a custom event handler object and setting properties on the custom
advisor. The operation object can have multiple custom event handler
objects and can communicate with each event handler object through a
separate **CustomMergeFeaturesAdvisor** object.

### Remarks
