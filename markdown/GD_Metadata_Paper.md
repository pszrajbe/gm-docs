# Format Values

The GeoMedia client understands the following values for the **Format**
property of metadata.\
\

  -------------------- -------------------------- -------------- ---------------- -------------------
  **Character/Memo**   **Boolean**                **Date**       **Currency**     **Number**
  Blank or Null \*     True/False \*              Date/Time \*   General Number   General Number \*
  Hypertext            Yes/No                     Time           Currency \*      Percent
    ---                On/Off                     Date           Fixed            Fixed
    ---                CustomPos/CustomNeg \*\*     ---          Standard         Standard
    ---                  ---                        ---          Percent          Percent
  -------------------- -------------------------- -------------- ---------------- -------------------

\
\* - Indicates appropriate default by data type\
\*\* - This represents user-defined boolean pairs\
