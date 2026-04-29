# GetUnitIDs Method

### Description

The **GetUnitIDs** method returns a collection of all unit
identification numbers that are applicable for a specified unit
category. The collection is returned as a
[**UnitIDs**](CS_UnitIDs_Object.htm) object.

### Syntax

object.**GetUnitIDs(*UnitType, Filter*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**UnitType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** UnitTypeConstants\
***Description:*** The measurement category (type).

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000103.htm) Select to display values for this
argument.

**Filter**

***I/O:*** Input ***R/O:*** Optional***DataType:*** Variant\
***Description:*** Can be used to restrict the returned unit IDs to be
of a certain type. When supplied, the *Filter* argument is interpreted
as a number that is a value from the *CSUnitConstants* enumerated type.
When the *Filter* argument is omitted, it defaults to a null filter,
which means there is no filtration and the returned collection of
**UnitIDs** will have all possible values for the given *UnitType*.

### Return Value

***DataType:*** **UnitIDs** collection object\
***Description:*** The **UnitIDs** collection contains the unit
identification numbers of all units applicable for the specified unit
category.

### Remarks

The *Filter* number is required to be appropriate to the given
*UnitType* argument. For example, you would not use an \"area\" type
filter (*csuArea*) with a \"distance\" type unit (*igUnitDistance*). A
practical example of using a filter would be to use the *UnitType*
*igUnitDistance* with the *Filter* number corresponding to
*csuPaperDistance*, which would be a request for a collection of linear
units that is filtered so that only those commonly used for paper units
will be included in the collection.

The [**UnitIDs.Count**](CS_Count_Property.htm) property returns the
total number of units applicable to the unit category. The
**UnitIDs.Item** method can return individual unit identification
numbers (unit names can be obtained by supplying a unit identification
as an argument to the [**GetUnitName**](CS_GetUnitName_Method.htm)
method).
