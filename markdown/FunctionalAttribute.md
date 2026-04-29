# FunctionalAttribute / FunctionalAttributes

The **FunctionalAttribute** object holds the definition of a
**FunctionalAttribute**, specifically the name and expression used to
calculate its value.

**Typelib:** PDBPipe  **ProgID:** FunctionalAttribute

+------------------------+---------------+----------------------------+
| Properties:            |               |                            |
+------------------------+---------------+----------------------------+
| Expression             | String        | r/w                        |
+------------------------+---------------+----------------------------+
| FieldName              | String        | r/w                        |
+------------------------+---------------+----------------------------+
| Format                 | String        | r/w                        |
+------------------------+---------------+----------------------------+
| Precision              | Long          | r/w                        |
+------------------------+---------------+----------------------------+
| TextLength             | String        | r/w                        |
+------------------------+---------------+----------------------------+

 

+--------------+---------------------+
| Methods:     |                     |
+--------------+---------------------+
| Append       | \[in\]              |
|              | FunctionalAttribute |
|              | FunctionalAttribute |
+--------------+---------------------+
| Remove       | \[in\] Long Index   |
+--------------+---------------------+

 

The[ FunctionalAttributes]{style="font-weight: bold;"} collection is a
standard collection object that hosts the definition of zero or more
[FunctionalAttribute]{style="font-weight: bold;"} objects.

[Typelib: ]{style="font-weight: bold;"}PDBPipe   [ProgID:
]{style="font-weight: bold;"}FunctionalAttributes

+------------------------+------------------------------------+---+
| Properties:            |                                    |   |
+------------------------+------------------------------------+---+
| Count                  | Long                               | r |
+------------------------+------------------------------------+---+
| Item                   | FunctionalAttribute                | r |
+------------------------+------------------------------------+---+

 

+---------------+---------------------+
| Methods:      |                     |
+---------------+---------------------+
| Append        | \[in\]              |
|               | FunctionalAttribute |
|               | FunctionalAttribute |
+---------------+---------------------+
| Remove        | \[in\] Long Index   |
+---------------+---------------------+
