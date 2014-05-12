### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Create docs/ page describing HDF5 metadata
* Probably shouldn't put redundant metadata into meters on disk.  e.g. building, dataset.  Instead infer these from HDF key.  And perhaps each meter object should just have a reference to its building which, in turn, has a ref to its dataset?
* Write Building class
* Write Dataset class
* Load REDD (need to consolidate metadata ideas)
  * Conversion script loads REDD as NILMTK in-mem structure and then dumps to disk using standard HDF dumper.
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
* Automatically chunk up large datasets so we don't try to load too much into mem.
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.

* Maybe port TimeFrame to Pandas so Pandas can have  Periods with arbitrary start and end dates 