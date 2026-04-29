#### Mode {#t367413 .heading4}

The Mode option will calculate the Mode value for each cell location
(i.e. if ten points fall in the same cell location, the number that
appears the most will be assigned to the cell location). If there is a
tie then the average of the numbers that appear most often will be
calculated.  If there is no mode (all numbers are unique), then a value
of VOID is assigned.

Example: Ten Points Sorted by Concentration (no tie)

  ------------ ------------- ----------- ------------- ----------- --------------- ---------------
  ID           Depth         Zone        Type          TypeShort   Concentration   AcceptedLevel
  **4971**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **0.18**        **2**
  **4512**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **0.36**        **2**
  **2157**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **0.42**        **2**
  **4053**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **2.3622**      **2**
  **2631**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **7.8**         **2**
  **261**      **Shallow**   **N16/2**   **Cadmium**   **Cd**      **8.4**         **2**
  **1209**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **9.6**         **2**
  **1683**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **25.8**        **2**
  **3105**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **25.8**        **2**
  **3579**     **Shallow**   **N16/2**   **Cadmium**   **Cd**      **161.4**       **2**
                                                                                    
  **Answer**   **25.8000**                                                          
  ------------ ------------- ----------- ------------- ----------- --------------- ---------------

Example: Ten Points Sorted by Concentration (tie)

  ------------ ------------- ----------- ---------------- ----------- --------------- ---------------
  ID           Depth         Zone        Type             TypeShort   Concentration   AcceptedLevel
  **4971**     **Shallow**   **N16/2**   **Cadmium**      **Cd**      **0.18**        **2**
  **4512**     **Shallow**   **N16/2**   **Naphtalene**   **Cd**      **0.36**        **2**
  **2157**     **Shallow**   **N16/2**   **Mercury**      **Cd**      **0.42**        **2**
  **4053**     **Shallow**   **N16/2**   **BAPeq**        **Cd**      **2.3622**      **2**
  **2631**     **Shallow**   **N16/2**   **Nickel**       **Cd**      **8.4**         **2**
  **261**      **Shallow**   **N16/2**   **Arsenic**      **Cd**      **8.4**         **2**
  **1209**     **Shallow**   **N16/2**   **Chromium**     **Cd**      **9.6**         **2**
  **1683**     **Shallow**   **N16/2**   **Copper**       **Cd**      **25.8**        **2**
  **3105**     **Shallow**   **N16/2**   **Lead**         **Cd**      **25.8**        **2**
  **3579**     **Shallow**   **N16/2**   **Zinc**         **Cd**      **161.4**       **2**
                                                                                       
  **Answer**   **17.1000**                                                             
  ------------ ------------- ----------- ---------------- ----------- --------------- ---------------

  17.100 = average of 8.4 and 25.8
