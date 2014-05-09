### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Experiment with using Meter class to store appliances (see notes in notebook 'multiple_appliances_per_meter')
* Change "good_sections" to "good_timeframes".
* Create docs/ page describing HDF5 metadata
* Change "EMeter" to "ElecMeter" or "ElectricityMeter".
* Implement Mains.__eq__ in the hope that it fixes Digraph's ability to hash it
* Use list to guarantee we always use attributes in the same order for hashing (in Mains and Appliance; can generalise between the two) 
* Write Electricity class
  * Implement code for finding proportion of energy submetered
* Write Building class
* Write Dataset class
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