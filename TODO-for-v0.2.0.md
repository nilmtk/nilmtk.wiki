### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Convert REDD importer to simple one-shot conversion script
  * finish NILM MEtadata YAML to HDF5 converter and use it in REDD.  See TODO at top of convert_redd.py
  * once sanity checks pass on REDD YAML metadata I've already written, finish REDD metadata for other houses
  * update convert_redd so it calls convert_yaml_to_hdf5
* can't use tuples / namedtuples as column labels.  Instead use hierarchical indicies???  [See this issue](https://github.com/nilmtk/nilmtk/issues/128#issuecomment-47367866)
  * search code (and tests and generate_test_data) for any Power or Energy classes and change these
  * remove measurements.py
  * add documentation
  * update WikiEnergy converter script
* modify code to handle new metadata schema
  * meters no longer have a 'category'
* write docs for converting a dataset.
* Disaggregate!!!
  * port over disaggregation algorithms
  * port over metrics algorithms
* Port over stats functions
* MeterGroup.select must handle multiple categories per appliance_type, and meter metadata
* Load full appliance_types information from NILM Metadata.  Use inheritance.  Load into Appliance.appliance_types.
* LocateGoodSectionsResults (and any new stats) need a `unify` method to add results from multiple channels.  Don't bother keeping info from each 'true' meter.  Instead pretend that we only have one meter.  So we expose `per_period` and `combined` as usual.  Done for `EnergyResults` although it needs to be re-written now that we use meterGroup, not multiple sensors per meter.  Need to use same pattern for other stats.
* write new tests which load a meter with multiple tables and run some stats through the pipeline.
* write more dataset converters
* metadata for WikiEnergy importer
* better `__repr__` for DataSet, Building and Electric

### Second iteration:

* rename TimeFrame to Interval
* Automatically chunk up large datasets so we don't try to load too much into mem.
* CSV export
* MeterGroup.select should look at meter metadata (e.g. floor) as well as appliance metadata
* Nodes need to specify which measurements to load
* Implement a MVP of a Pipeline node for writing data back to disk.
* Maybe port TimeFrame to Pandas so Pandas can have Periods with arbitrary start and end dates 
* Consider this problem: say we're using data from my (Jack's) house.  We know that there are lights which are directly connected to the lighting circuit; and there is also another meter downstream of the lighting circuit (the kitchen lights).  Maybe we need a function which returns the power demand for a selected meter; minus the power demand of any immediately downstream meters.  Before implementing this, I need to think if this would actually ever be required.
* implement the import and export of learnt appliance models using the NILM Metadata `[appliance model](https://github.com/nilmtk/nilm_metadata/blob/master/schema/appliance_model.json)' schema.
* meter_devices:measurements is a list of dicts, not a list of Measrement objects.  Need to convert to Measurement objects on load.