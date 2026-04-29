# IGMCustomFunctionPackage Interface

### Description

The expression system of GeoMedia is a powerful tool; advanced users and
application developers have found numerous ways to leverage the
flexibility of its syntax and the richness of its delivered function
set. The **IGMCustomFunctionPackage** lets you develop and install a
*custom function* into the expression system, making the system
extensible to solving a broader range of application-specific problems.

The GeoMedia functional attribute system provides the following types of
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

Any given custom function is of one of these types, and it is
implemented in an object, called a *custom function package*, that may
contain one or more functions. The package that contains custom
functions must implement the **IGMCustomFunctionPackage** interface.
Each function is identified by a sequential ID within the package, and
each function exposes its definition to applications that interact with
the package. A product may deliver any number of custom function
packages, each containing any number of functions.

The package also provides the means of evaluating a custom function and
retrieving its value(s). The evaluation of a custom function is provided
when its **Value** property is referenced and when input values are
retrieved from parameters. The parameters are given to the package
through the **Parameters** property.

Each function can be distinguished from another using its name and group
name. The group name is optional unless the function name is ambiguous.
All functions delivered with GeoMedia have unique names. An application
developer can develop custom functions to augment those delivered with
GeoMedia, but cannot guarantee unique function names. To overcome this,
the application can define group names for custom functions, which can
be used to distinguish the functions\' names. All functions delivered
with the GeoMedia applications have the group name *GeoMedia*.

The expression system solves many types of problems in GeoMedia. The
custom function system provides even greater flexibility. However,
expressions are not appropriate for solving every type of problem, and
it is important that the developer of a custom function understand the
limitations of the expression system. The examples below illustrate
cases in which expressions or custom functions are not the optimal
solution:

- Function parameters can be only simple scalar types, not objects.
- Functions must generally evaluate as a \"black box,\" operating solely
  on what they have been given through their parameters.
- Functions must operate on the active record(s); they do not have
  awareness of the entire recordset context. The following are examples
  of functions for which the calculation of a value for one record would
  require awareness of the values in other records, making them
  ill-suited for custom functions:
  - Sorting
  - Ranking
  - Calculating recordset-wide minimum or maximum
  - Assigning a unique identifier or sequential number

See the following sections for additional information:

[Registering a Custom Function Package](DB_Registration.htm)\
\
[Implementing Scalar Functions](DB_Scalar_functions.htm)\
[Implementing Aggregation Functions](DB_Aggregation_functions.htm)\
[Implementing Expansion Functions](DB_Expansion_functions.htm)\
[Implementing Cluster Functions](DB_Cluster_functions.htm)\
\
[Sample Implementations of Custom
Functions](DB_Sample_Implementation.htm)\
