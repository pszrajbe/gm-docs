#### Manage Edge Match Rules {#t341677 .heading4}

Manage Edge Match Rules allows you to create, review, and edit rules
used to govern the edge matching process.  The command takes three
GeoMedia connections as input: a connection to store rules, and two
connections that contain features for which rules are created.  (It is
possible to use the same connection repeatedly to satisfy the input
requirements.)  Once the inputs have been specified,  you select feature
classes to be edge matched, and create rules dictating when and how the
edge matching occurs.  Rules control the circumstances under which
features are edge matched (through detection parameters, attribute
filtering and attribute comparisons), and how the resulting edge match
geometries are created (through resolution parameters).  The output of
the command is a set of database tables that store all the rules.
