### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Load REDD 
  * set appliance instance!
  * `ElectricityMeter` needs to know how to get its `mains` set during loading.
  * think more about this new idea to allow meters to have a 'category'.  Bad idea?
  * Test pulling data from REDD
  * write code to dump HDF to disk
* better `__repr__` for DataSet, Building and Electric
* MeterGroup.select must handle multiple categories per appliance_type, and meter metadata
* Disaggregate!!!
  * Look at v0.1 examples of disaggregation.  Implement all pre-processing necessary
  * copy over disaggregation algorithms
  * copy over metrics algorithms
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