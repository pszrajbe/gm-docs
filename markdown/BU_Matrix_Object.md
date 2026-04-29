# Matrix Object

### Description

The **Matrix** object represents a 4x4 matrix. The elements of the
matrix can be returned or modified through the **GetElement** and
**SetElement** methods, respectively. The first three row vectors of the
matrix can be returned or modified through the **Row0**, **Row1**, and
**Row2** properties which are represented as **Vector** objects.
Likewise, the first three column vectors of the matrix can be returned
or modified through the **Column0**, **Column1**, and **Column2**
properties. The fourth row vector of the matrix which contains the
translation elements can be returned or modified through the
**Translation** property.

Methods for the **Matrix** object provide the following controls:

- Set an individual element.
- Return an individual element.

### Remarks

The first three rows and columns of the **Matrix** object contain
rotation information and scaling. The following example shows how to
create matrices with rotation, scaling, and transformation:

\
\'\
\' Rotate about z-axis\
\'\
Dim rotation As New Matrix rotation.SetElement 0, 0, Cos(45# \*
DegreesToRadians) rotation.SetElement 0, 1, Sin(45# \* DegreesToRadians)
rotation.SetElement 1, 0, -rotation.GetElement(0, 1) rotation.SetElement
1, 1, rotation.GetElement(0, 0) \'\
\' Scaling\
\'\
Dim scaling As New Matrix scaling.SetElement 0, 0, 2# \' Scale x by 2
scaling.SetElement 1, 1, 3# \' Scale y by 3 scaling.SetElement 2, 2, 0.5
\' Scale z by 1/2 \'\
\' Translation\
\'\
Dim translation As New Matrix translation.SetElement 3, 0, 100# \'
translate x by 100 translation.SetElement 3, 1, 500# \' translate y by
500 translation.SetElement 3, 2, 0# \' translate z by 0
