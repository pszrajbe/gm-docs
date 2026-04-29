# OverrideAddCoincidentVertex Event

### Description

The **OverrideAddCoincidentVertex** event is raised to give the event
handler the ability to override the operation\'s add coincident vertex
behavior with its own.

### Syntax

object\_**OverrideAddCoincidentVertex(*Cancel, Overridden,
CoincidentVertexAdded*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** On input, if the *Overridden* argument is False, then
on output, this argument is set by the event handler to indicate whether
or not to cancel the operation\'s adding of a coincident vertex to the
snapped feature without overriding it. The default value is False. On
input, if the *Overridden* argument is True, the operation ignores this
argument.

**Overridden**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** On input, this argument indicates whether or not
another event handler has already overridden the operation\'s add
coincident vertex behavior. If True, none of the argument values can be
changed. If False, then on output, if the *Cancel* argument is False,
this argument is set by the event handler to indicate that the
operation\'s add coincident vertex behavior was overridden. For the
first event handler, the default value is False. If the *Cancel*
argument is True, this argument is ignored by the operation.

**CoincidentVertexAdded**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** On input, if the *Overridden* argument is True, this
argument indicates whether or not another event handler has already
added a coincident vertex. On input, if the *Overridden* argument is
False, then on output, if the *Cancel* argument is False, and the
*Overridden* argument is True, this argument is set by the event handler
to indicate whether or not a coincident vertex was added. The default
value is False in this case. If either the *Cancel* argument is True, or
the *Overridden* argument is False, the operation ignores this argument.

### Remarks
