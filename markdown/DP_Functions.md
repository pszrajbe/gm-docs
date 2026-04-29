# Functions

The GeoMedia functional attributes provides the following types of
functions:

- **Scalar** functions operate on a single value and then return a
  single value. Scalar functions can be used wherever an expression is
  valid.
- **Aggregation** functions operate on a collection of values but return
  a single, summarizing value.
- **Expansion** functions operate on a single value (usually a geometry
  value) and then return multiple values.
- **Cluster** functions operate on multiple values and then return
  multiple values.

Each function can be distinguished from another using its name and group
name.

Group name is optional unless the function name is ambiguous.

All functions delivered with GeoMedia have unique names.

All functions delivered with GeoMedia have the group name "GeoMedia".

Example of use of the scope operator for an implementation of the MAX
function:

- GeoMedia.max(Salary)
