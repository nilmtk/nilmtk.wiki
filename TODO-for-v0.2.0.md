### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Loader (or Store?) should add a `look_ahead` attribute: a DF with 10 samples.  
* LocateGoodSectionsNode shouldn't use reframe index!  Instead use `look_ahead` to tell if last sample is start of gap or not.  Also keep state in LocateGoodSectionsNode to record whether last chunk ended with a good section or bad section.
* Finish LocateGoodSectionsNode
  * Write and test LocateGoodSectionsResults
* Implement `bookend_gaps_with_zeros`
* Write tests for EnergyNode which actually test that it's getting its sums correct on power data with gaps (but that first needs to be processed by bookend_gaps_with_zeros)
* Test requirement checking in Pipeline (build a simple pipeline with a few nodes which add postconditions and make sure it does the right thing!)
* pipeline needs an `iterchunks(required_measurements)` function.  Push a chunk through the pipeline and then spit out a processed DF, ready for use by train / disaggregate functions.
* Implement some functions in Meter class that make use of Pipeline (to make sure the basic design works)
* Build and test Appliance, Building, ApplianceGroup etc... Focus very tightly on building the MVP to allow data to be loaded and fed to disaggregation code.  Only after this MVP has been implemented and tested, then write more stats functions etc.
* build code to select Appliances based on metadata etc

### Second iteration:

* Load one complete dataset, with metadata (probably REDD or UK-DALE)
* Automatically chunk up large datasets so we don't try to load too much into mem.
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.