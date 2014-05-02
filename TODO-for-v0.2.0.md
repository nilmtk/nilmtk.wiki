* implement handling of 'gap' in timeframe.adjacent
* write tests for timeframe.adjacent and merge
* Finish LocateGoodSectionsNode
  * Write and test LocateGoodSectionsResults
* Implement a test pre-processing filter bookend_gaps_with_zeros
* Write tests for EnergyNode which actually test that it's getting its sums correct on power data with gaps (but that first needs to be processed by bookend_gaps_with_zeros)
* Test requirement checking in Pipeline (build a simple pipeline with a few nodes which add postconditions and make sure it does the right thing!)
* Implement some functions in Meter class that make use of Pipeline (to make sure the basic design works)
* Implement a MVP of a Pipeline node for writing data back to disk.
* Load one complete dataset, with metadata (probably REDD or UK-DALE)
* Build and test Appliance, Building, ApplianceGroup etc... build code to select Appliances based on metadata

Second iteration:

* Automatically chunk up large datasets so we don't try to load too much into mem.
* Nodes need to specify which measurements to load
