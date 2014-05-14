### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Load REDD 
  * finish REDDStore.  Start from map_redd_labels_to_nilmtk
  * Build REDDStore.  Do not bother implementing code to cope with multiple chunks, just assume we only ever load one chunk, and raise error if we try to load more chunks.
  * Test pulling data from REDD
  * write code to dump HDF to disk
* better __repr__ for DataSet, Building and Electric
* MeterGroup.select must handle multiple categories per appliance_type, and meter metadata
* Disaggregate!!!
  * Look at v0.1 examples of disaggregation.  Implement all pre-processing necessary
  * copy over disaggregation algorithms
  * cope over metrics algorithms
* There's some confusion about whether to keep `ElectricityMeter.identifier` in metadata or not.  On disk, it will probably be held in `meterX.metadata`, although it could be kept in `meterX.identifier`?  Need to tidy up and reduce confusion between `ElectricityMeter.__init__` and `.load`.  Maybe, for testing, use a dummy DataStore?
* Port over stats functions
* Load full appliance_types information from NILM Metadata.  Use inheritance.  Load into Appliance.appliance_types.
* Load at least 2 datasets.
* CSV export.

### Second iteration:

* Load one complete dataset, with metadata (probably REDD or UK-DALE)
* MeterGroup.select should look at meter metadata (e.g. floor) as well as appliance metadata
* Automatically chunk up large datasets so we don't try to load too much into mem.
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.

* Maybe port TimeFrame to Pandas so Pandas can have  Periods with arbitrary start and end dates 