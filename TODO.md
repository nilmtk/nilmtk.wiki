* remove out of data wiki pages and notebooks 
* docs on adding new disagg algo, adding new metrics, point from dev docs to v0.1 code 

Functions described in docs that could be implemented easily in code : 
* select top k appliances https://github.com/nilmtk/nilmtk/issues/142
* Fill appliance gaps 
* activity distribution 

Consider defining metadata defaults e.g if upstream isn't set then default to 0. And meter devices could have a "default_for_upstream"  setting.  See [this issue in NILM Metadata](https://github.com/nilmtk/nilm_metadata/issues/8)

Blog. Background. Plans for future features. No plans for big architectural changes to the core. Instead focus on polishing the core. 

... 


* train_test_split (see nilmtk.cross_validation.train_test_split in v0.1) https://github.com/nilmtk/nilmtk/issues/135
* load only required measurements
* automatically decide size of chunk
* Do we still need Hashable?  Try making ElecMeter and Appliance
  inherit from Object.
* stats.totalenergy._energy_for_chunk looks wasteful. Why not, for
  each AC type, find cumulative energy > energy > power and then
  only run _energy_for_power_series on one column per AC type.
* Disaggregate!!!
  * port over FHMM
  * port over remaining metrics functions
* Port remaining over stats functions
* LocateGoodSectionsResults (and any new stats) need a `unify` method to add results from multiple channels.  Don't bother keeping info from each 'true' meter.  Instead pretend that we only have one meter.  So we expose `per_period` and `combined` as usual.  Done for `EnergyResults` although it needs to be re-written now that we use meterGroup, not multiple sensors per meter.  Need to use same pattern for other stats.
* write more dataset converters

* Docs:
  * describe measurements


* CSV export
* Nodes need to specify which measurements to load
* Maybe port TimeFrame to Pandas so Pandas can have Periods with arbitrary start and end dates 
* Consider this problem: say we're using data from my (Jack's) house.  We know that there are lights which are directly connected to the lighting circuit; and there is also another meter downstream of the lighting circuit (the kitchen lights).  Maybe we need a function which returns the power demand for a selected meter; minus the power demand of any immediately downstream meters.  Before implementing this, I need to think if this would actually ever be required.
* implement the import and export of learnt appliance models using the NILM Metadata `[appliance model](https://github.com/nilmtk/nilm_metadata/blob/master/schema/appliance_model.json)' schema.

* High Freq
* Better algos
* Hart's algos
* More tests
