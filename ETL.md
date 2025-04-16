### Data Extraction
 * There are two methods for extracting data from source systems. 
    * Full extraction: This works best for smaller tables. Easy to build.
    * Incremental extraction: This works best for large tables, and it works only when it’s possible to identify all the changed information 
 * there are two ways to extract the data: online and offline. In online extraction, the extraction process can connect directly to the source system
   to access the source tables, or it may connect to an intermediate system that stores changes to the data in a preconfigured manner (for example, in 
   transaction logs or change tables).
 * How to Determine What Data Has Changed Since the Last Extraction:
   * Timestamps: the most preferable option and the easiest to implement
   * Change data capture: Source system should support CDC. If you need near-real-time data warehousing, where you
     can see changes to the source system reflected in the data warehouse within a few seconds, CDC can be the key enabling technology.
   * Partitioning
   * Database triggers: If source system does not support CDC
   * MERGE statement: This option is usually the last resort if no other options are possible. It can place a considerable burden on the DW, 
     particularly if the data volumes are large. 


