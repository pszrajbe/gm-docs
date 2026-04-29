# BursaWolf Object

### Description

The **BursaWolf** object defines parameters for the Bursa-Wolf datum
transformation model. Bursa-Wolf has seven model parameters. The first
three are shift parameters (between the centers of two ellipsoids that
model the earth), the second three are rotations (Euler angles of
rotation), and the last is the scale difference (between respective
geocentric systems).

Properties for the **BursaWolf** object provide the definition of the
following information:

Three translations (**DeltaX**, **DeltaY**, and **DeltaZ**) between the
centers of two reference ellipsoids used in definitions of the
respective geodetic datums.

Euler Angles of rotation (**OmegaX**, **OmegaY**, and **OmegaZ**)
applied at the origin of the initial Cartesian geocentric coordinate
system in order to bring it parallel to the resultant Cartesian
geocentric coordinate system.

Difference in scale (**DeltaScale**) between the initial Cartesian
geocentric coordinate system and the resultant Cartesian geocentric
system.
