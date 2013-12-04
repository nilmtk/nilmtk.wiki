# Broad aims

[scikit-learn](http://scikit-learn.org/stable/)'s API is a lovely model to try to emulate.

We should read [Buitinck et al 2013](http://dtai.cs.kuleuven.be/lml/papers/lml2013_api_sklearn.pdf) from Scikit-Learn and see how we can write our codebase on similar lines. Another article to read is Daoud Clarke's blog post "[Why I Love Scikit-Learn](http://daoudclarke.github.io/machine%20learning%20in%20practice/2013/09/18/why-i-love-scikit-learn/)". Everything fits beautifully into the pipeline:

1. Load dataset
2. Preprocess: Feature extraction, Filter ,etc
3. Divide into test/train; Cross Validation
4. Train
5. Test
6. Score

## Information flow and example

First, we can convert from several different datasets to [nilmtk's standard file format](https://github.com/nilmtk/nilmtk/wiki/File-formats).  We have functions for loading each dataset into memory as a `DataSet` object.  You could either proceed with nilmtk disaggregation using this data or, if you just want to use nilmtk as a file format converter, you can export the data back to disk as our standard format.

```python
dataset = nilmtk.dataset.load_hes('hes.csv') # load into memory as DataSet object (based on Pandas Panel?)
dataset.export('hes.h5') # export to disk as standard format
dataset.print_summary_stats() # print summary stats of dataset (number of houses; uptime; etc)
building = dataset['house1'] # extract aggregate and appliance data for house1 as Pandas DataFrame
```

To start disaggregation,  we first instantiate an object which will be responsible for learning what appliances look like and then for disaggregating an aggregate timeseries:

```python
disaggregator = nilmtk.disaggregate.ms_nalm.MS_NALM()
```

In this specific example, we're using George Hart et al's MS_NALM algorithm.  The common interface to all the NILM algorithms is defined in the abstract base class `nilmtk.disaggregate.Disaggregator`.  `MS_NALM` is a subclass of `Disaggregator`.  One of the ultimate aims of the `nilmtk` is that, in order to swap the disaggregation algorithm, you just need to use a different subclass of `Disaggregator`.

Next, we need to teach our `Disaggregator` object to recognise appliances (e.g. to learn that a fridge uses 50-300 Watts when running):

```python
for appliance in ['train_fridge1.h5', 'train_fridge2.h5', 'train_kettle1.h5', ...]:
    disaggregator.train(appliance)
```

Each appliance is modelled using a subclass of `nilmtk.appliance.Appliance`.  Different `Disaggregators` use different `Appliance` models.  For example, `MS_NALM` uses `ApplianceFSM` (Appliance Finite State Machine) which represents each appliance state as a node in a `NetworkX` graphical model.

Next, if we haven't done so already, we need to load our aggregate data:

```python
aggregate = nilmtk.dataset.load('aggregate_test.h5') # can accept .h5 or .csv
```
`load` just wraps Pandas's `load_csv` and `HDFStore`.

`aggregate` is now a Pandas DataFrame where each row is a time step and columns labels are one of `voltage | active | apparent | reactive`.  Of course, some datasets record just `apparent` power, some record just `active`, some record `active` and `reactive` etc.  i.e. lots of combinations are possible!

Let's assume that we have voltage, so let's normalise using the voltage (as per Hart 1992):

```python
aggregate = nilmtk.preprocessing.normalise(aggregate)
```

And now let's remove any insanely large values:

```python
aggregate = nilmtk.preprocessing.filter(aggregate, how='remove_larger_than', threshold=10000)
```

(**or should we just do: `MAX_POWER = 10000; aggregate = aggregate[aggregate > MAX_POWER]` ???**)

Now we can disaggregate!

```python
appliance_estimates = disaggregator.disaggregate(aggregate)
```

Internally, `disaggregate` first extracts features from the `aggregate` data using functions defined in `nilmtk.feature_detectors`.  For example, `MS_NALM` uses `nilmtk.feature_detectors.steady_states`.  Feature detectors take a Pandas DataFrame as their input (and possibly some other parameters to modify their behaviour) and return a DataFrame.  Different feature detectors provide different outputs so the meaning of each column of the DataFrame varies from feature detector to feature detector.  In the case of `steady_states`, each row represents a detected steady state; the index is the start time of the steady state; the first column is the end time; and the second column is the mean power of the steady state.

`appliance_estimates` is now a DataFrame (matrix) where each row is a time slice and columns are appliances.
Each element of this matrix holds a tuple describing:
* estimated appliance state
* estimated appliance power consumption

If you wanted, you could now output the appliance estimates as a CSV or HDF5 file:

```python
nilmtk.format_converters.export_dataframe(appliance_estimates, 'appliance_estimates.h5')
```

Some `Disaggregators` will be capable of reporting confidences.  Retrieve this with:

```python
confidences = disaggregator._confidences
```

`confidences` will be a DataFrame with the same structure as the one returned by `disaggregate()` but where each element represents the confidence of the estimate as a value between 0 and 1.

Plot standard set of performance metrics:

```python
ground_truth = nilmtk.load_ground_truth('individual_appliance_data.h5')
fig = nilmtk.metrics.std_performance_metrics(appliance_estimates, 
                                             ground_truth)
plt.show()
```

# API

Ultimately, the full API documentation will be automatically extracted from the code, probably using [Sphinx](http://sphinx-doc.org/).  Below are some initial plans...

# Pre-processing

## Supplied by NILMTK:

`nilmtk.preprocessing`

* [calibration](https://github.com/nilmtk/nilmtk/issues/1)
* [normalise using voltage](https://github.com/nilmtk/nilmtk/issues/2) (as per Hart 1992)
* [contiguous time slices](https://github.com/nilmtk/nilmtk/issues/3)
* [mains data with greater than x% available in appliance stream as well](https://github.com/nilmtk/nilmtk/issues/4). Interesting to know how different approaches fare when say only top 2 loads were instrumented (more scalable and realistic) v/s when everything is instrumented (more lab like)

## Supplied by one-line call to Pandas 

(**Should nilmtk.preprocessing wrap these?**)

* downsample (either by averaging multiple samples or throwing away unneeded data to simulate the way some home energy monitors sample!)
* smooth
* remove “insane” values

# Format conversion

`nilmtk.format_converters`

#### Input: This module can take as input following data:

1. One of the available NILM datasets (available as CSV) + other optional parameters such as weather, water meter
2. Data accessible by HTTP REST calls (for real systems)

#### Output: Following formatted CSV and HDF store

1. Power traces
    1. Aggregate data (M samples X N features; indexed on Unix timestamp)
    2. Appliance data (M' samples X N' features for each appliance; indexed on Unix timestamp)
    3. Power Metadata 
         ```
{
    "home": {
        "occupants": 2,
        "area": 400,
        "phases": 2
    },
    "mains": {
        "features": [
            {
                "type": "power",
                "name": "real_power",
                "dtype": "float",
                "units": "W",
                "feature_index": 1
            },
            {
                "type": "power",
                "name": "apparent_power",
                "dtype": "float",
                "units": "W",
                "feature_index": 2
            },
            {
                "type": "voltage",
                "name": "phase_voltage",
                "dtype": "float",
                "units": "V",
                "feature_index": 3
            }
        ],
        "timezone": "GMT",
        "sample_rate": 1,
        "rated_voltage": 230
    },
    "appliances": {
        "features": [
            {
                "type": "voltage",
                "name": "rated_voltage",
                "dtype": "float",
                "units": "V",
                "feature_index": 2
            },
            {
                "type": "power",
                "name": "real_power",
                "dtype": "float",
                "units": "W",
                "feature_index": 1
            }
        ],
        "appliance_list": [
            {
                "type": "heating",
                "phase": 1,
                "rated_power": 1330,
                "rated_states": 2,
                "index": 3
            }
        ]
    }
}

         ```
Some of the fields are optional (eg. house information), while some of the fields are necessary (eg. mains.features)

2. Optional Traces
TODO: Need to figure out how to store them. I think we need to think from a use case perspective. Possibly think about NIOM?

## DataSet class

`nilmtk.format_converters.DataSet`

# Disaggregation

`nilmtk.disaggregate`

See code example above.  The basic pattern is: instantiate a subclass of `Disaggregator` and then call `train` to teach the disaggregator object what each appliance looks like and then call `disaggregate` to disaggregate.

# Performance metrics of the disaggregation

`nilmtk.metrics`

# Statistics describing power data

`nilmtk.stats`

* histograms of on-durations
* correlations with weather data
* etc...


