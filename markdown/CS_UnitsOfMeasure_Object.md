# UnitsOfMeasure Object

### Description

The **UnitsOfMeasure** object performs conversions between units of
measure and manages user-defined measurement units.

Methods for the **UnitsOfMeasure** object perform the following
operations:

- Return the unit identification number for a specified unit name and
  unit category (type)
- Access a **UnitIDs** object which allows enumeration of all units for
  a specified unit category (type)
- Return the unit name for a given unit identification number
- Return the base unit identification number for a specified unit
  category (type)
- Convert between units of a single unit category (such as feet to
  meters)
- Create, delete, and load user-defined measurement units

The **UnitsOfMeasure** object contains predefined measurement units
(such as meter, square miles, and so forth). Measurement units are
grouped by unit category (distance, volume, mass, and so forth) which
are also predefined. Each unit category has a base unit (such as meters
for distance). All other units in the category are defined by their
relationships to this base unit.

Unit categories and measurement units have a name and an identification
number. The name describes the unit category or measurement unit. For
example, distance is a category name, and ft (for feet) is a measurement
unit name.

The identification number is a Long value which may correspond to a
predefined constant. Constants exist for unit categories and for
measurement units. For example, *igUnitAngle* (Long value = 2) is the
identification number for the angle unit category; *igAngleRadian* (Long
value = 77) is the identification number for the radian unit of measure.

### Remarks

The **UnitsOfMeasure** object also contains methods for creating
measurement units (but not unit categories). These units are called
user-defined units. The purpose for user-defined units is to create
units of measure that are not included in the predefined units. For
example, if a distance unit was needed for half meters, a user-defined
unit could be created.

User-defined units must be created for existing unit categories. They
also must have a linear relationship (conversion factor) with the unit
category\'s base unit. For example, with the distance type, the half
meter unit would have a conversion factor of 0.5, which is the number of
base units (meters) in a half meter. User-defined units also allow
offsets. For example, with the temperature type, the relationship
between Celsius and the base Kelvin units is defined by an offset of
273.15.

User-defined measurement units are saved in the system registry and may
be loaded from the registry during subsequent invocations of an
application. Loading brings into the run-time system the unit
identification numbers which are used to return the unit name, perform
conversion, and allow deletions (user-defined units only).

The identification numbers for user-defined units are unique Long values
which are generated when the units are first created. These numbers are
in a different range from the predefined constants for the predefined
units.
