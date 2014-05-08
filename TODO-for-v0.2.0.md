### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Build ApplianceGroup.  Something like this:
  * (Have a look at ideas from ipythonnotebook I wrote a week or two ago)
  * ApplianceGroup keeps a DataFrame with columns: dataset, building, type, instance, Appliance (obj).  (Or just keep a list?  The nice thing about keeping a list is that we can use exactly the same code no matter if we're grouping by appliance type or by category or whatever...)
  * have a `merge` method to allow multiple ApplianceGroups to be merged (basically the opposite of Select)
* Load REDD (need to consolidate metadata ideas)
  * Conversion script loads REDD as NILMTK in-mem structure and then dumps to disk using standard HDF dumper.
* Disaggregate!!!
  * Look at v0.1 examples of disaggregation.  Implement all pre-processing necessary
  * copy over disaggregation algorithms
  * cope over metrics algorithms
* Port over stats functions
* Load full appliance_types information from NILM Metadata.  Use inheritance.  Load into Appliance.appliance_types.
* Load at least 2 datasets.
* CSV export.

### Second iteration:

* Load one complete dataset, with metadata (probably REDD or UK-DALE)
* Automatically chunk up large datasets so we don't try to load too much into mem.
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.