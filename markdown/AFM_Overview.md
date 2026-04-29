# AFM Overview

AFM models real world objects, and their behaviors, in the relational
database by a system of metadata tables. It allows the administrator to
create associations between specific feature classes as well as rules
controlling their geometric connectivity and the allowable number of
connections (cardinality). For example, AFM could be set up to allow
water mains to be connected to valves, tees, crosses, and hydrant tees.
A hydrant tee could also be connected to a hydrant pipe, which in turn
could be attached to a hydrant. In doing so, a hydrant could not be
connected directly to a water main. A tee must have three connected
pipes while a coupler must have two.
