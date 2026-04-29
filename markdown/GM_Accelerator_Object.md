# Accelerator Object

### Description

The **Accelerator** object represents a single keyboard accelerator. The
accelerator binds a command with a keyboard mnemonic (such as Alt-O).
The command is identified by a unique code number, and the keyboard
mnemonic is identified by its ASCII code.

The accelerator can be new, pre-defined (default), or modified. A new
accelerator is an **Accelerator** object created through automation.
Adding the **Accelerator** object to its collection and then updating
the collection stores the accelerator bindings in the accelerator table.
New **Accelerator** objects exist until the collection is reset to
default values or the **Accelerator** object is removed.

Pre-defined **Accelerator** objects exist in the application\'s resource
file. They are already part of the **Accelerators** collection.
Pre-defined **Accelerator** objects can be removed or modified. However,
unlike new **Accelerator** objects, pre-defined **Accelerator** objects
can be recalled (with their original definitions) from the
application\'s resource file.

Modified **Accelerator** objects are pre-defined **Accelerator** objects
that have been redefined. For example, the accelerator key may be
changed from its pre-defined binding. Modifications are stored in the
accelerator table and remain in the registry until the **Accelerator**
object is redefined or removed or until the collection is reset.

An **Accelerator** object is defined or modified through its properties.
These properties provide the following controls for and information
about the accelerator:

- The unique identification number for the command that is bound to the
  keyboard mnemonic.
- The key code for the keyboard mnemonic.
- A pointer to the **Application** object and to the parent object.

### Remarks

After adding or removing an **Accelerator** object, use the **Update**
to save the change in the registry. Otherwise, the removed accelerator
reappears, and an added accelerator does not appear in the accelerator
table at the next instance of the application. Removing an
**Accelerator** object from or adding an **Accelerator** object to the
collection without updating the collection does not save the change in
the table.
