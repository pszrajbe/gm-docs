# Overview

This section describes the concepts of the Advanced Feature Model.

**                          AFM Class Components**

![](afmclasscomponents.gif){border="0" vspace="0" hspace="0"}

**                          AFM Instance Components**

![](afminstancecomponents.gif){border="0" vspace="0" hspace="0"}

**[Feature Model]{#FeatureModel}**

The Feature model represents one connection to a GeoMedia warehouse.
This warehouse contains metadata information that defines an abstract
view on the underlying data tables. The AFM metadata storage can be
thought of as a dictionary that translates the view of data from its
physical form as stored in a GDO warehouse to a purely logical form
represented by a set of feature classes. Several dictionaries can be
used to translate the same physical data to different logical
interpretations. One AFM metadata storage can address data in a single
GDO data warehouse.

![](PW_00000000.gif){border="0" vspace="0" hspace="0"}

**[Feature]{#Feature}**

A Feature can be understood as one object from the real world, modeled
by the Advanced Feature Model. The real world object can be physical,
such as a river, a road, or a parcel, or it can be logical, such as a
relationship between two features. Features can be simple or complex.
Simple features are described by a set of numeric or textual attributes.
Complex features can consist of other features. An example of a complex
feature is an airport that may consist of runways, roads, parcels,
buildings, and so forth, which themselves are features. Application
programmers can access and manipulate features through feature
interfaces. Features can be broken down into operations and rules,
attributes (also known as properties), and association roles (also known
as relationships).

**[Feature Class]{#FeatureClass}**

A Feature Class defines how a feature appears to the user and what a
user can do with the feature. A Feature Class consists of a collection
of attributes, operations, event handlers, rules, and association roles.
The Feature Class defines the set of features it contains, and each
feature satisfies certain constraints defined by the Feature Class. In
database terms, a Feature Class can be seen as a table or a view on the
underlying database. The Feature Class provides the capability to
traverse across the set of features. Feature Classes can also inherit
from other Feature Classes.

**[Selection]{#Selection}**

The **GSelection** object is returned from the **OpenSelection** method
of the **GFeatureClass** interface. Although the object returned is a
**GRecordset** object, the selection object can be retrieved by
requesting the \"Selection\" extension using the **GetExtension** method
of the **GRecordset** object. The **GSelection** object provides the
programmer with the criteria used to open a selection.

**[Attribute Class]{#AttributeClass}**

Attribute Classes are grouped together by a Feature Class. The Attribute
Class describes the contents of a Feature Class. The Attribute Class can
be seen as a column definition in the underlying database. The Attribute
Class can contain operations, event handlers, and rules. An Attribute
Class can also inherit from other Attribute Classes of an inherited
Feature Class.

**[Attribute]{#Attribute}**

The **GAttribute** object is the instance data of an attribute class for
a specified feature instance. It behaves much like the **Value**
property of a **GField** object of a **GRecordset**.

**[Association Role Class]{#AssociationRoleClass}**

Association Role Classes are grouped together by a Feature Class. The
Association Role Class describes the way a Feature Class can interact
with another Feature Class. The Association Role Class defines three
types of relationships. These relationships are Primary key to Foreign
key, Foreign key to Primary key, and Primary key to Primary key using a
connectivity table. Association Role Classes can inherit from other
Association Role Classes of an inherited Feature Class. The Association
Role Class can contain operations, event handlers, and rules.

**[Association Role]{#AssociationRole}**

The **GAssociationRole** object provides the user with information about
related feature instances. This includes traversing, connectivity
information, testing for the ability to associate, and methods to
associate or disassociate.

**[Operation Class]{#OperationClass}**

An Operation Class is a behavior that is associated with a data-bound
object in the model. A data-bound object can have many Operation Classes
associated with it. Together with the intelligence provided by a
data-bound object, the Operation Classes specify all that an application
programmer can do with an object. There are three data-bound objects in
the model: features, attributes, and association roles. Examples of
feature operations are \"Delete,\" \"Update,\" \"Locate,\" and so forth.
Examples of attribute operations are \"Extend Geometry\" and \"Move
Geometry.\" Examples of association role operations are \"Associate\"
and \"Disassociate.\"

**[Operation]{#Operation}**

The **GOperation** object provides behaviors that can be performed on
one or more data-bound objects. There are three data-bound objects in
the system: features, attributes, and association roles.

**[Rule Class]{#RuleClass}**

A Rule Class is a law or set of laws to which a particular data-bound
object should adhere. Rules have two purposes. First, they provide a way
to validate the state of the model through their own validation logic.
Second, they provide laws/rules that the model can use when performing
operations or handling events to guarantee the integrity of the model.
Rules, like operations, are properties of a data-bound object.

**[Rule]{#Rule}**

The **GRule** object provides laws that should be enforced by the
behaviors (operations) to ensure the integrity of the model as it is
created/maintained. In addition, the rule object will validate a single
data-bound object.

**[Event Handler]{#EventHandler}**

An Event Handler is invoked when an event in the feature model occurs.
The **GEventHandler** object enables a programmer to do processing
before and/or after an event occurs in the feature model. The
**GFeatureClass**, **GAttributeClass**, and **GAssociationRoleClass**
objects support events. In addition, the **GOperationClass** object may
also support events, but it is not required to. The feature class,
attribute class, and association role class objects all have
well-defined event interfaces, while the operation class has an
interface that will vary based on the operation type. Examples of events
are inserting a feature, creating a relationship between two features,
deleting features, and so forth.\
