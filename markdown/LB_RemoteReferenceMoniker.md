# RemoteReferenceMoniker

### Description

The **RemoteReferenceMoniker** is the moniker that completely identifies
the Library repository in which the object resides. It is represented as
a string of parameters that can uniquely identify an object instance in
the Library.

### Syntax

\<LibraryConnectionName\>, \<ProgID\>,\<Identifier\>

where:

LibraryConnectionName -- The library connection in which the remote
object is located.

ProgID -- The ProgID of the object instance from the Library.

Identifier -- For flat collections, the name of the object. For nested
collections (QueryFolder, StyleFolder), a \'\|\' (OR) delimited string
that represents the entire folder hierarchy and ends with the name of
the object.

**Note**: The moniker syntax for Queues and Searches is identical to
that of Queries. The only difference is the root folder name in the
identifier part of the moniker. It starts with either \"Queues\|\...\",
\"Searches\|\...\" or \"Queries\|\...\", respectively.

### Examples

The following examples assume that the name of the LibraryConnection is
*EnterpriseConnection*.

- If a connection object named "Access Connection 1" were present in the
  library, its RemoteReferenceMoniker would be: "EnterpriseConnection",
  "GeoMedia.Connection", "Access Connection 1".
- If an attribute query object named "Attribute Query of States" were
  present in the library, its RemoteReferenceMoniker would be:
  "EnterpriseConnection", "GeoMedia.Query", "Queries\|Attribute Query of
  States".
- If the "Counties" feature class under the category "USCounties" were
  present in the library, the RemoteReferenceMoniker would be:
  "EnterpriseConnection", "GeoMedia.Query",
  "Categories\|USCounties\|Counties".
