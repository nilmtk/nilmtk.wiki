### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Build ApplianceGroup.  Something like this:
  * (Have a look at ideas from ipythonnotebook I wrote a week or two ago)
  * ApplianceGroup keeps a DataFrame with columns: dataset, building, type, instance, Appliance (obj).  (Or just keep a list?  The nice thing about keeping a list is that we can use exactly the same code no matter if we're grouping by appliance type or by category or whatever...)
  * have a `merge` method to allow multiple ApplianceGroups to be merged (basically the opposite of Select)
* Load REDD (need to consolidate metadata ideas)
* Disaggregate!!!
* Build and test Appliance, Building, ApplianceGroup etc... Focus very tightly on building the MVP to allow data to be loaded and fed to disaggregation code.  Only after this MVP has been implemented and tested, then write more stats functions etc.
* Write tests for EnergyNode which actually test that it's getting its sums correct on power data with gaps (but that first needs to be processed by LocateGoodSections)
* Test requirement checking in Pipeline (build a simple pipeline with a few nodes which add postconditions and make sure it does the right thing!)
* build code to select Appliances based on metadata etc

### Second iteration:

* Load one complete dataset, with metadata (probably REDD or UK-DALE)
* Automatically chunk up large datasets so we don't try to load too much into mem.
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.