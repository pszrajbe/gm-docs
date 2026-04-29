# GPickList Object

The pick list object is a standalone object that is used by the
attribute class object. Its purpose is to provide a list of
descriptive/possible values for an attribute class. The values that are
actually stored in the database can either be the same values or a
different (more efficient) set of values.

### Supported Interfaces

The **GPickList** object supports the following interfaces:

- [**GPickList Interface**](PW_GPickList_Object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The following properties exist in the **GPickList** object as a part of
the **GPersistData** object.

  --------------------------- --------------- -------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**           **Data Type**   **Required**   **Comments**
  gmplAttributeFilter         vbString        No             Sets or returns a string that represents the attribute filter that will be used to return the results for the pick list.
  gmplDescriptionFieldNames   vbVariant       Yes            Sets or returns a string or an array of strings, which is one or more field names that represent the description part of a pick list. The order in the array is the order that they are returned. The value in this property can be a string if there is only one description field.
  gmplPickListName            vbString        Yes            Sets or returns a string representing the name of the pick list object.
  gmplTableName               vbString        Yes            Sets or returns a string, which is the name of the table containing the pick list entries.
  gmplValueFieldName          vbString        Yes            Sets or returns a string value that represents the name of the field that contains the values of the pick list.
  --------------------------- --------------- -------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
