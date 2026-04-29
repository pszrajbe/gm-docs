# GAssociationRoleClass Object

Association Role Classes are grouped together by a Feature Class. The
Association Role Class describes the way a Feature Class can interact
with another Feature Class. The Association Role Class defines three
types of relationships. These relationships are Primary key to Foreign
key, Foreign key to Primary key, and Primary key to Primary key using a
connectivity table. Association Role Classes can inherit from other
Association Role Classes of an inherited Feature Class. The Association
Role Class can contain operations, event handlers, and rules.

### Supported Interfaces

The **GAssociationRoleClass** object supports the following interfaces:

- [**GAssociationRoleClass
  Interface**](PW_GAssociationRoleClass_Object.htm)

- [**GInheritance Interface**](PW_GInheritance_object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The following table describes the persistable properties of the
**GAssociationRoleClass** object. The properties are exposed through the
**GPersist** interface via the **GPersistData** object and through the
**GPersist** interface via the **PropertyDefinitions** property.

  ------------------------------------- --------------------- ------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**                     **Data Type**         **Required**                         **Comments**
  gmarcAssociatedClass                  vbObject              Yes, if not abstract                 Sets or returns an object reference that represents the associated feature class.
  gmarcAssociatedKeyNames               vbVariant             No                                   Sets or returns an array of strings that represents the attribute class names in the associated feature class that correspond to a unique index in the associated feature class. This property is required if the index being used is not the primary index of the feature class.
  gmarcAssociationRoleClassType         vbString              No                                   Sets or returns a string that represents the type of the association. The default value is gmartStandard. Other available values are gmartOwner and gmartOwned.
  gmarcAssociationRoleClassName         vbString              Yes                                  Sets or returns a string that is the Name of the **GAssociationRoleClass** object.
  gmarcConnectivityAssociatedKeyNames   vbVariant             See Comments                         Sets or returns an array of strings which represent the attribute class names in the connectivity feature class that correspond to the associated feature classes\' key attribute class names. This property is required if the relationship uses a connectivity table or if the relationship is PK/FK (primary key/foreign key). If PK/FK, the key names are attribute class names that represent a FK in the associated feature class.
  gmarcConnectivityClass                vbObject              Yes, if not abstract. See Comments   Sets or returns an object reference that represents the feature class that will hold the connectivity information. If the connectivity class object is the same as the associated feature class object or is the same as the parent feature class object, the relationship does not use a connectivity table, but instead is a PK/FK or FK/PK relationship.
  gmarcConnectivityParentKeyNames       vbVariant             See Comments                         Sets or returns an array of strings which represent the attribute class names in the connectivity feature class that correspond to the parent feature classes\' key attribute class names. This property is required if the relationship uses a connectivity table or if the relationship is FK/PK (primary key/foreign key). If FK/PK, the key names are attribute class names that represent a FK in the parent feature class.
  gmarcEventHandlers                    vbArray \| vbObject   No                                   Sets or returns an array of **GEventHandler** objects.
  gmarcOperationClasses                 vbArray \| vbObject   No                                   Sets or returns an array of **GOperationClass** objects.
  gmarcParentKeyNames                   vbVariant             No                                   Sets or returns an array of strings which represent the attribute class names in the parent feature class that correspond to a unique index in the parent feature class. This property is required if the index being used is not the primary index of the feature class.
  gmarcRuleClasses                      vbArray \| vbObject   No                                   Sets or returns an array of **GRuleClass** objects.
  ------------------------------------- --------------------- ------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
