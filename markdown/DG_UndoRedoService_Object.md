# UndoRedoService Object

### Description

The **UndoRedoService** logs information about database modifications
such as deletes, edits, and inserts so that those modifications can be
"undone".

Properties for the **UndoRedoService** object provide the following
controls:

- Enable or disable the UndoRedo system.
- Specify the number of Modification Groups stored that can be undone.

Methods for this object provide the following capabilities:

- Specify the database modifications that are available for Undo.
- Group multiple database modifications together as a single \"undo\"
  operation.
- Undo database modifications or redo database modifications that have
  been undone.
- Clear all database modifications logged with the UndoRedo Service.

### Remarks

The UndoRedo Service places all database modifications in a Modification
Group. A Modification Group contains information about one or more
database modifications. The UndoRedo Service is a stack operation. That
is, it can only undo Modification Groups sequentially. Undo operations
begin with the most recent. They are redone in the reverse order.

This service only performs undo or redo operations on OriginatingPipe
recordset modifications. The **UndoRedoService** monitors the status of
the modified recordsets and clears itself of all logged modifications if
one of the modified recordsets is closed.

Only one instance of the UndoRedo Service is created during a single
instance of your application. Attempting to create it multiple times
within the application returns the existing instance of the object. Once
your application exits, the **UndoRedoService** object is destroyed.
Therefore, modifications created in one invocation cannot be undone or
redone in a separate instance of your application.
