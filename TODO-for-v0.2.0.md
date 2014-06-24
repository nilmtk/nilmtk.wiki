### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* test appliance with multiple meters
* metadata for WikiEnergy importer
* ElecMeter only stores a single table.  For dual-supply appliances and split-phase mains, use MeterGroup.
* Maybe the dataset loading mechanics could be simplified by having a 'set_of_buildings' in DataSet?  What about tracebase?  The current implementation is actually fairly minimal.
* Convert REDD importer to simple one-shot conversion script
* automatically add 'dataset' name to buildings and meters on import
* write docs for converting a dataset.
* Disaggregate!!!
  * port over disaggregation algorithms
  * port over metrics algorithms
* Port over stats functions
* think more about this new idea to allow meters to have a 'category'.  Bad idea?
* better `__repr__` for DataSet, Building and Electric
* MeterGroup.select must handle multiple categories per appliance_type, and meter metadata
* Load full appliance_types information from NILM Metadata.  Use inheritance.  Load into Appliance.appliance_types.
* LocateGoodSectionsResults (and any new stats) need a `unify` method to add results from multiple channels.  Don't bother keeping info from each 'true' meter.  Instead pretend that we only have one meter.  So we expose `per_period` and `combined` as usual.  Done for `EnergyResults`.  Need to use same pattern for other stats.
* write new tests which load a meter with multiple tables and run some stats through the pipeline.
* write more dataset converters

### Second iteration:

* Automatically chunk up large datasets so we don't try to load too much into mem.
* CSV export
* MeterGroup.select should look at meter metadata (e.g. floor) as well as appliance metadata
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.
* Maybe port TimeFrame to Pandas so Pandas can have Periods with arbitrary start and end dates 
* Consider this problem: say we're using data from my (Jack's) house.  We know that there are lights which are directly connected to the lighting circuit; and there is also another meter downstream of the lighting circuit (the kitchen lights).  Maybe we need a function which returns the power demand for a selected meter; minus the power demand of any immediately downstream meters.  Before implementing this, I need to think if this would actually ever be required.
* implement the import and export of learnt appliance models using the NILM Metadata `[appliance model](https://github.com/nilmtk/nilm_metadata/blob/master/schema/appliance_model.json)' schema.
* meter_devices:measurements is a list of dicts, not a list of Measrement objects.  Need to convert to Measurement objects on load.