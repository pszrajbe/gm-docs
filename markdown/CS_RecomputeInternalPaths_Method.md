# RecomputeInternalPaths Method

### Description

The **RecomputeInternalPaths** method updates the path array for an
**AltCoordSystemPath** object.

### Syntax

object.**RecomputeInternalPaths**

### Elements

**object**

Required. The **AltCoordSystemPath** object.

### Remarks

The internal path array within the **AltCoordSystemPath** object governs
point transformations across the transformation chain represented by the
**TransLinks** collection. Therefore, when one of the transformation
link objects is changed in any way that affects its transformation
capabilities (a change to projection algorithm parameters within a
coordinate system link, for example) the **AltCoordSystemPath** object's
internal path array should be updated using the
**RecomputeInternalPaths** method.
