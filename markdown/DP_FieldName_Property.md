# FieldName Property

### Description

The **FieldName** property sets or returns the name of the output field
for the functional attribute.

### Syntax

object.**FieldName**

### Elements

**object**

Required. The **FunctionalAttribute** object.

### DataType

Read-Write string

### Remarks

This property is used as the name of the expression and the name of the
output field. This name must be unique in the collection of
**FunctionalAttributes**. This name must be unique in the collection of
**GFields** in **OutputRecordset** too. It must satisfy GDO identifier
name rules (start with a letter, and include letters, numbers, and
underscores).

A **FunctionalAttribute** can be used for evaluating expressions without
outputting the resulting values to a GDO field. In this case, the
**FieldName** property is optional.
