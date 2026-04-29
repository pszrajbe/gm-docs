# AttributePickListRule Object

The **AttributePickListRule** object compares an attribute value to the
valid values in the defined PickList.

### Supported Interfaces

The **AttributePickListRule** object supports the following interface:

- [**GRule**](ms-its:GPWAdvancedFeatureModel.chm::/PW_GRule_Object.htm)

The **Validate** method returns True if the attribute value exists in
the PickList that is defined for the attribute. If False, the *Reason*
parameter returned on the **Validate** method is, \"Attribute PickList
Error: The value of \<AttributeClassName\> is not in
\'\<PickListName\>\' PickList.\"
