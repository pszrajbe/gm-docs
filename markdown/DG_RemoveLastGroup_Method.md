# RemoveLastGroup Method

### Description

The **RemoveLastGroup** method removes the last group in the
**UndoRedoService** created by the **BeginGroup** and saved by the
**EndGroup** method.

### Syntax

object.**RemoveLastGroup()**

### Elements

**object**

Required. The **UndoRedoService** object.

### Remarks

Typically, you call this method to handle error conditions for which you
do not want to keep the last created group. Removing a group prevents
you from undoing or redoing database modifications previously stroed in
that group.

If an error is detected when making database modifications and the
**EndGroup** method has not been called, call the **EndGroup** method
with the **SaveGroup** parameter set to **False.** Do this instead of
calling the **EndGroup** method with the **SaveGroup** parameter set to
**True** and then calling **RemoveLastGroup** method. The reason for
this is that calling the **EndGroup** with a **SaveGroup** parameter set
to **False** restores the **UndoRedoService** to the state prior to the
**BeginGroup** method call. See **Remarks** of the **EndGroup** method.

This method cannot be called between calls to **BeginGroup** and
**EndGroup**.
