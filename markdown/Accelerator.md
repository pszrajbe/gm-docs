# Accelerator / Accelerators

**Accelerator** object contains a single keyboard accelerator.

**Typelib:** GeoMedia  **ProgID:** GeoMedia.Accelerator

  ----------------- ---------- -----
  **Properties:**               
  Application       Object     r
  CommandID         Long       r/w
  Flags             Constant   r/w
  Key               Long       r/w
  Parent            Object     r
  ----------------- ---------- -----

[Accelerators]{style="font-weight: bold;"} is a collection of
Accelerator objects.

  ----------------- -------- ---
  **Properties:**             
  Application       Object   r
  Count             Long     r
  Parent            Object   r
  ----------------- -------- ---

 

  -------------- ----------------------------
  **Methods:**    
  Add            \[in\] Object pAccelerator
  Item           \[in\] long nIndex
  Remove         \[in\] long nIndex
  ResetAll        
  -------------- ----------------------------
