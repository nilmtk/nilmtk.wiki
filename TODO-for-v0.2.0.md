### First iteration

Basic aim is to build, as quickly as possible, the minimum viable product (MVP) to allow the new architecture to deliver processed data to the disaggregation code.

* Disaggregate!!!
  * Look at v0.1 examples of disaggregation.  Implement all pre-processing necessary

Here's Nipun's code from NILMTK v0.1:

```python
import nilmtk.preprocessing.electricity.building as prepb
def preprocess_redd(building):
    building.utility.electric = building.utility.electric.sum_split_supplies()
    building = prepb.downsample(building, rule='1T')
    building = prepb.fill_appliance_gaps(building)
    building = prepb.drop_missing_mains(building)
    building = prepb.make_common_index(building)
    building.utility.electric.mains[(1,1)].rename(columns={Measurement('power','apparent'): Measurement('power','active')}, inplace=True)
    building = prepb.filter_contribution_less_than_x(building, x=5)
   
    return building
```

maybe something like this is the way to go for v0.2:

```python
mains_good_sections = find good sections in mains
for submeter in elec.submeters():
    # building = prepb.filter_contribution_less_than_x(building, x=5)
    if submeter.contribution(mains_energy) < 5:
        continue
    power_series = submeter.power_series(mains_good_sections)
    power_series = power_series.resample('1T') # need to make sure 
    # resample stays in sync with mains power_series.  Maybe want reindex???
    # If we're careful then I think we can get power_series with index
    # in common with mains, without having to post-process it
    # like prepb.make_common_index(building)
    insert zeros
    fill forwards
    yield processed Series for disaggregator.train()
```


  * copy over disaggregation algorithms
  * copy over metrics algorithms
* Port over stats functions
* think more about this new idea to allow meters to have a 'category'.  Bad idea?
* Test pulling data from REDD
* write code to dump HDF to disk
* better `__repr__` for DataSet, Building and Electric
* MeterGroup.select must handle multiple categories per appliance_type, and meter metadata
* Load full appliance_types information from NILM Metadata.  Use inheritance.  Load into Appliance.appliance_types.
* LocateGoodSectionsResults (and any new stats) need a `unify` method to add results from multiple channels.  Don't bother keeping info from each 'true' meter.  Instead pretend that we only have one meter.  So we expose `per_period` and `combined` as usual.  Done for `EnergyResults`.  Need to use same pattern for other stats.
* write new tests which load a meter with multiple tables and run some stats through the pipeline.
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