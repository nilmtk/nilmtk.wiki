### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* changes to make NILMTK comply with NILM Metadata:
  * in ElecMeter metadata:
    * rename `preprocessing` to `preprocessing_applied`
    * add `statistics` for `good_sections` and `energy` etc
    * do not store `good_sections_located` and `energy_computed`; infer these from the presence in statistics.
  * need to remove doc strings describing metadata from NILMTK and link to relevant documentation.
  * we're no longer storing `dataset`, `building` etc in ElecMeter.  Maybe this argues again for having a separate `identifier` property of ElecMeter?
* If I stick with using dict for elec_meters then change poster and paper.
* in `ElectricityMeter`, don't put `device` into metadata, instead have a `device` property.  This will require some refactoring of Pipeline.
* have a think about merging `Electricity` class into `MeterGroup`.
* Load REDD 
  * `ElectricityMeter` needs to know how to get its `mains` set during loading.
    * Thinking about `Mains` and `DualSupply`. The simplest thing might be to:
      * <strike>allow `ElectricityMeter` to store a list of keys</strike>
      * <strike>modify `pipeline.run()` so it iterates over keys</strike>
      * <strike>create a `pipeline._add_results_from_each_dataframe`</strike>
      * <strike>fold `Mains` class into `ElectricityMeter`.  Refactor tests.</strike>
      * <strike>really not sure ElectricityMeter should store a `mains` attribute.  Perhaps we should just pass that into any functions which require knowledge of what mains is doing?</strike>
      * modify REDDStore so it loads dual-supply appliances with dual keys.
      * each stats node needs a `unify` method to add results from multiple channels.  Don't bother keeping info from each 'true' meter.  Instead pretend that we only have one meter.  So we expose `per_period` and `combined` as usual.  Done for `EnergyResults`.  Need to use same pattern for other stats.
      * write new tests which load a meter with multiple tables and run some stats through the pipeline.
      * Advantages of this approach: 1) fairly simple. 2) single code base can handle 'normal' meters, dual-supply mains, dual-supply appliances, 3-phase.
      * Disadvantages: breaks the one-to-one mapping between `ElectricityMeter` objects and physical meters.  Maybe think of another name for the class?  'MeterModule'?  I think I'll stick with 'ElectricityMeter' and just live with the fact that there isn't a 1:1 mapping.

* Disaggregate!!!
  * Look at v0.1 examples of disaggregation.  Implement all pre-processing necessary
  * copy over disaggregation algorithms
  * copy over metrics algorithms
* Port over stats functions
* think more about this new idea to allow meters to have a 'category'.  Bad idea?
* Test pulling data from REDD
* write code to dump HDF to disk
* better `__repr__` for DataSet, Building and Electric
* MeterGroup.select must handle multiple categories per appliance_type, and meter metadata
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
* Consider this problem: say we're using data from my (Jack's) house.  We know that there are lights which are directly connected to the lighting circuit; and there is also another meter downstream of the lighting circuit (the kitchen lights).  Maybe we need a function which returns the power demand for a selected meter; minus the power demand of any immediately downstream meters.  Before implementing this, I need to think if this would actually ever be required.
* implement the import and export of learnt appliance models using the NILM Metadata `[appliance model](https://github.com/nilmtk/nilm_metadata/blob/master/schema/appliance_model.json)' schema.
* meter_devices:measurements is a list of dicts, not a list of Measrement objects.  Need to convert to Measurement objects on load.