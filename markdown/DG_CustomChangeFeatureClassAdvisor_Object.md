# CustomChangeFeatureClassAdvisor Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

The **Change Feature Class** command provides the ability to change the
underlying store to which the feature belongs. This functionality is
implemented in a ChangeFeatureClass operation, and the command uses the
operation. This provides some flexibility for customizing the
ChangeFeatureClass functionality by providing a different
ChangeFeatureClass operation or by writing an EventHandler to override
or extend the behavior of this ChangeFeatureClass operation.

The ChangeFeatureClass operation lets you modify the underlying store of
a single feature instance. In addition, it provides the events that will
enable the customization of specific behaviors through the use of the
**CustomChangeFeatureClassAdvisor** object. The ChangeFeatureClass
operation replicates most of the functionality of the **Change Feature
Class** command with respect to a single feature. The command invokes
the operation once for each feature in the select set and maintains the
responsibility for handling scenarios in which the user cancels off of
the **Properties** dialog box.

The **CustomChangeFeatureClassAdvisor** object is created by the
ChangeFeatureClass operation and is used by it to communicate with an
EventHandler. The **CustomChangeFeatureClassAdvisor** object also
implements the **CustomChangeFeatureClassManager** interface, which the
ChangeFeatureClass operation uses. The
**CustomChangeFeatureClassManager** is used for raising events from the
ChangeFeatureClass operation to an EventHandler and for setting
properties on the **CustomChangeFeatureClassAdvisor** object. The
ChangeFeatureClass operation can have multiple EventHandlers and
communicates with each EventHandler through a separate
**CustomChangeFeatureClassAdvisor** object.

During the process of changing the underlying store of a feature
instance, the Operation raises the events noted below (in sequence)
through the **CustomChangeFeatureClassAdvisor** interface to each of the
following EventHandlers:

- **BeforeOperation**, indicating that it has started the process.
- **InvokeSubOperation**, indicating the Properties operation is being
  invoked.
- **BeforeWriteResult**, indicating that the properties reflect new
  values, but the database has not been updated with the result.
- **AfterWriteResult**, indicating that the results have been updated to
  the database.
- **AfterOperation**, indicating that the process has ended.

Operation raises any Before\* event to the controlling object first and
then to EventHandlers. The After\* event is raised in the reverse order.
If any Before\* event is canceled by an EventHandler, only those
EventHandlers that did not cancel the event receive the After\* event.
If any Before\* event is canceled by the controlling object, the
corresponding Before\* and After\* events are not raised to any
EventHandlers.

### Remarks
