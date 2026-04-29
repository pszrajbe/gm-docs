# Groups Object

           

Description

The Groups object is a collection of Group objects on the Sheet
object.  A Group object can contain individual objects.  Iterating
through a Group object finds all of the types of objects that are
included in the group.

Typically, a Group object is a temporary collection of objects that is
used to manipulate a set of objects as a single object.  A group
contains two or more graphic objects, or it contains other Group
objects.  A Group object has the same common properties and methods as a
typical graphic object, such as the Visible property, but it also owns
other methods and properties in which to manipulate objects, indicative
of its behavior such as the Ungroup or AddToGroup methods.  All
properties and methods of the associated 2-dimensional graphic objects
apply also to the Group object.

To create a Group object, use the SelectSet object and add the elements
to group together.  Then use an Add method on the Groups collection to
create the group.  To add a Line2d object to a sheet, use one of the Add
methods from the Lines2d collection.  To add a Line2d object to a group,
the object must first be in a select set.  Then add it to the group with
the AddToGroup method.

When a Group object is created, it is assigned a unique name.  The name
consists of two parts.  The first part is the type of object, which for
groups is igGroup.  The second part of the name is a unique Integer.

When an element is created, iterate through the collection to find all
elements of a specific type for the Sheet or Group object.  Likewise,
iterate through the Sheets or Groups collections to get all the objects
that are part of the Sheet or Group object.

Note:  The parent of the 2-dimensional geometry object that is in a
group is the Group object.  The collection is a means by which to
iterate through these objects.  Group objects can be placed
interactively through the GUI.
