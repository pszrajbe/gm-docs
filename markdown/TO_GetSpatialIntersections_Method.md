# GetSpatialIntersections Method

### Description

The **GetSpatialIntersections** method constructs a collection of
interacting features from any two groups. It filters out pairs that do
not satisfy the given filter and returns all remaining pairs in a
**SpatialIntersections** object.

### Syntax

object.**GetSpatialIntersections(*first_group_ind, second_group_ind,
filter*)**

### Elements

**object**

Required. The **TopoSystem** object.

**first_group_ind**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: Provides the index of one group which is to
participate in the spatial intersections comparison.

**second_group_ind**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** long\
***Description:*** Provides the index of another group which is to
participate in the spatial intersections comparison.

**filter**

***I/O***: **** Input ***R/O***: **** Required ***DataType***: ****
long\
***Description:*** *Filter* is determined by two nine-intersection
matrices --- 'minus' matrix and 'plus' matrix (packed together into a
long integer). The eight least significant bits represent the 'plus'
matrix, and the next eight bits represent the 'minus' matrix. It is
assumed that the bottom-right elements of both matrices are always zero,
so eight bits are enough to represent each of them. See the [Topology
Spatial Operator Constants](TO_untitled00000033.htm) for predefined
values which can be used for this parameter.

### Return Value

***DataType***: **SpatialIntersections**\*\
***Description:*** See
[**SpatialIntersections**](TO_SpatialIntersections_Object.htm) Object.

### Remarks

To be in the result set, a pair of interacting features must satisfy the
following condition: Its nine-intersection matrix must have a 1 in at
least one of the cells that is non-zero in the 'plus' matrix, and it
must have zeros in all cells in which the 'minus' matrix has 1s (ones).

This method can return Nothing if there are no pairs of interacting
features that satisfy the given filter condition.
