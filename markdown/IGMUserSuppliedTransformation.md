# IGMUserSuppliedTransformation

The[ IGMUserSuppliedTransformation]{style="font-weight: bold;"}
interface supports coordinate transformation where the algorithm is
defined and implemented external to GeoMedia.

[Typelib:]{style="font-weight: bold;"} UserSuppliedTransformation  
[ProgID:]{style="font-weight: bold;"} n/a

+---------------------------------------------+--------------+---------+
| Properties:                                 |              |         |
+---------------------------------------------+--------------+---------+
| ConfigurationParameters                     | String       | r/w     |
+---------------------------------------------+--------------+---------+

 

+-------------------------+-------------------+
| Methods:                |                   |
+-------------------------+-------------------+
| IsTransformationValid   | \[in\] Constant   |
|                         | InputPointType,\  |
|                         | \[in\] Constant   |
|                         | OutputPointType,\ |
|                         | \[in\] Constant   |
|                         | TransDirection,\  |
|                         | \[out\] Boolean   |
|                         | IsValid           |
+-------------------------+-------------------+
| TransformPoints         | \[in\] Constant   |
|                         | InputPointType,\  |
|                         | \[in\] Constant   |
|                         | OutputPointType,\ |
|                         | \[in\] Constant   |
|                         | TransDirection,\  |
|                         | \[in/out\]        |
|                         | Variant array of  |
|                         | Doubles Points( ) |
+-------------------------+-------------------+
