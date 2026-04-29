# Registering a Custom Function Package

A custom function package must be registered with the expression system,
in order for its functions to be made available for use in expressions.
Each custom function package must create one registry key under:

\[HKEY_LOCAL_MACHINE\\SOFTWARE\\Intergraph\\\<product\>\\\<version\>\\CustomFunctionPackages\]\
"\<ProgID\>"=""\
"\<ProgID\>"=""\
"\<ProgID\>"=""\
"\<ProgID\>"=""\
...\
"\<ProgID\>"=""\

The key \<product\> is a host product, for example "GeoMedia
Professional."

The key \<version\> is, for example, \<14.00\> depending on the version
into which the package is installed.

The key \<ProgID\> is the ProgID of the package which encapsulates the
custom functions.

Here is the example of the current custom function packages installed
into GeoMedia Professional version 2014:

\[HKEY_LOCAL_MACHINE\\SOFTWARE\\Intergraph\\GeoMedia
Professional\\14.00\\CustomFunctionPackages\]\
\"GeoMedia.DateTimeFunctions\"=\"\"\
\"GeoMedia.GeometryFunctions\"=\"\"\
\"GeoMedia.LogicalFunctions\"=\"\"\
\"GeoMedia.MathFunctions\"=\"\"\
\"GeoMedia.MiscFunctions\"=\"\"\
\"GeoMedia.StatisticalFunctions\"=\"\"\
\"GeoMedia.TextFunctions\"=\"\"\
\"GeoMedia.ViewFunctions\"=\"\"\
