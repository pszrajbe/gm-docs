**Spatial Operator Constants**

Constant Value Meaning

*gmsqMeet* 1 Includes only features referenced by the first record set
that meet features referenced in the second record set.

***gmsqOverlap*** 2 Includes only features referenced by the first
record set that overlap features referenced in the second record set.

***gmsqContains*** 3 Features referenced by the first record set contain
features referenced in the second record set.

***gmsqContainedBy*** 4 Features referenced by the first record set are
contained in the second record set.

***gmsqEntirelyContains*** 5 Features referenced by the first record set
completely contain the features referenced in the second record set. The
boundaries of the features cannot touch in any way; everything must be
interior.

***gmsqEntirelyContainedBy*** 6 Features referenced by the first record
set are completely contained in the second record set. The boundaries of
the features cannot touch in any way; everything must be interior.

***gmsqSpatiallyEqual*** 7 Includes only features referenced by the
first record set that are spatially equal to features referenced in the
second record set.

***gmsqTouches*** 8 Includes only features referenced by the first
record set that intersect features referenced in the second record set.

***gmsqWithinDistance*** 9 Includes only features within a specified
distance (set by the Distance property) in the output record set. Equal
to *gmsqTouches* plus the defined distance.
