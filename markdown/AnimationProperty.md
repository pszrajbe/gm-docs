# AnimationProperty / AnimationProperties

The **AnimationProperty** object is a member of the
**AnimationProperties** collection.

**Typelib:** PView   **ProgID:** GeoMedia.AnimationProperty

+------------------------+---------------------------------------+-----+
| **Properties:**        |                                       |     |
+------------------------+---------------------------------------+-----+
| Expression             | String                                | r-w |
+------------------------+---------------------------------------+-----+
| Name                   | String                                | r-w |
+------------------------+---------------------------------------+-----+
| Parent                 | Object                                | r   |
+------------------------+---------------------------------------+-----+
| TransitionInterval     | Long                                  | r-w |
+------------------------+---------------------------------------+-----+
| TransitionType         | StyleTransitionTypeConstants          | r-w |
+------------------------+---------------------------------------+-----+
| Value                  | Variant                               | r/w |
+------------------------+---------------------------------------+-----+

 

The **AnimationProperties** object is a collection that holds
**AnimationProperty** objects.

**Typelib:** PView  **ProgID:** Not creatable

+:-------------------+:------------------------------------------+:----+
| **Properties:**    |                                           |     |
+--------------------+-------------------------------------------+-----+
| Count              | Long                                      | r   |
+--------------------+-------------------------------------------+-----+
| Item               | \[in\] Variant vIndex,\                   | r   |
|                    | \[ret\] AnimationProperty ReturnValue     |     |
+--------------------+-------------------------------------------+-----+
| RepetitionType     | RepetitionTypeConstants                   | r-w |
+--------------------+-------------------------------------------+-----+
| RepetitionFactor   | Variant                                   | r-w |
+--------------------+-------------------------------------------+-----+

 

+--------------+----------------------+
| **Methods:** |                      |
+--------------+----------------------+
| Append       | \[in\]               |
|              | AnimationProperty    |
|              | pAnimationProperty,\ |
|              | \[in, optional\]     |
|              | Variant vIndex       |
+--------------+----------------------+
| Remove       | \[in\] Variant       |
|              | vIndex,\             |
|              | \[ret\]              |
|              | AnimationProperty    |
|              | ReturnValue          |
+--------------+----------------------+

 
