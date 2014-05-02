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

*NOTE THAT THIS NEEDS TO BE UPDATED!  IT IS CURRENTLY INCORRECT!  PLEASE SEE [OUR PAPER](http://arxiv.org/abs/1404.3878) FOR A DESCRIPTION OF THE API FOR NILMTK v0.1.0.  THINGS WILL CHANGE A LITTLE FOR v0.2.0*

### Loading and converting NILM datasets

We can convert from several different datasets to
[nilmtk's standard file format](https://github.com/nilmtk/nilmtk/wiki/File-formats).
We have functions for loading each dataset into memory as a `DataSet`
object.  You could either proceed with nilmtk disaggregation using
this data or, if you just want to use nilmtk as a file format
converter, you can export the data back to disk as our standard
format.

```python
dataset = nilmtk.dataset.hes.HES()
dataset.load('hes.csv') # load original HES data directly into memory
dataset.export('hes_converted.h5') # export to disk as nilmtk standard format
dataset.print_summary_stats() # print number of houses; uptime; etc
building = dataset.buildings['house1'] # extract aggregate and appliance data for house1
aggregate = building.get_aggregate() # aggregate is now a DataFrame
```

`aggregate` is now a Pandas DataFrame where each row is a time step
and columns labels are some combination of `voltage | active | apparent |
reactive`.  Of course, some datasets record just `apparent` power,
some record just `active`, some record `active` and `reactive` etc.
i.e. lots of combinations are possible!

### Disaggregation

To start disaggregation, we first instantiate an object which will be
responsible for learning what appliances look like and then for
disaggregating an aggregate timeseries:

```python
disaggregator = nilmtk.disaggregate.ms_nalm.MS_NALM()
```

In this specific example, we're using George Hart et al's MS_NALM
algorithm.  The common interface to all the NILM algorithms is defined
in the abstract base class `nilmtk.disaggregate.Disaggregator`.
`MS_NALM` is a subclass of `Disaggregator`.  One of the ultimate aims
of the `nilmtk` is that, in order to swap the disaggregation
algorithm, you just need to use a different subclass of
`Disaggregator`.

#### Training the Disaggregator object

Next, we need to teach our `Disaggregator` object to recognise
appliances (e.g. to learn that a fridge uses 50-300 Watts when
running):

Under the hood, each appliance is modelled using a subclass of
`nilmtk.appliance.Appliance`.  Different `Disaggregators` use
different `Appliance` models.  For example, `MS_NALM` uses
`ApplianceFSM` (Appliance Finite State Machine) which represents each
appliance state as a node in a `NetworkX` graphical model.

There are three options for training the system
to recognise appliances (not all options are supported by all
Disaggregators):

##### Train from appliance data only

You can train just from appliance data (e.g. if you show the system
enough examples of different 'fridges' then it should be able to spot a fridge
in most new houses):

```python
appliances = {'fridge': ['fridge1.csv', 'fridge2.csv'],
              'kettle': ['kettle1.csv', 'kettle2.csv']}
disaggregator.train_on_appliances(appliances)

test_building = building
# Code below uses test_building
```

In this situation, splitting the aggregate dataset into 'train' and
'test' sets is not necessary (because there is already a hard
distinction between the training (appliance) data and the test
(aggregate) data).

##### Train from both aggregate and associated appliance data

If you have a dataset which records individual appliance
activations simultaneously with aggregate power then train it on a
whole Building object:

```python
train, test = nilmtk.cross_validation.train_test_split(building, test_size=0.4)
disaggregator.train_supervised_on_aggregate(train.aggregate, train.appliances)
```

`train_test_split` returns two new Building objects.

##### Train from aggregate data only

```python
disaggregator.train_unsupervised_on_aggregate(train.aggregate)
```

#### Saving and loading previous trained models

```python
# Export the trained model
disaggregator.save_model('model.json')

# Load learnt model
disaggregator.load_model('model.json')
```

### Pre-process aggregate data

Let's assume that we have voltage, so let's normalise using the
voltage (as per Hart 1992):

```python
train.aggregate = nilmtk.preprocessing.normalise(train.aggregate)
```

And now let's remove any insanely large values:

```python
train.aggregate = nilmtk.preprocessing.filter(train.aggregate,
                                              how='remove_larger_than',
                                              threshold=10000)
```

(**or should we just do: `MAX_POWER = 10000; aggregate = aggregate[aggregate > MAX_POWER]` ???**)

### Now we can disaggregate!

```python
test_building.appliance_estimates = disaggregator.disaggregate(test_building)
```

Internally, `disaggregate` first extracts features from the
`aggregate` data using functions defined in
`nilmtk.feature_detectors`.  For example, `MS_NALM` uses
`nilmtk.feature_detectors.steady_states`.  Feature detectors take a
Pandas DataFrame as their input (and possibly some other parameters to
modify their behaviour) and return a DataFrame.  Different feature
detectors provide different outputs so the meaning of each column of
the DataFrame varies from feature detector to feature detector.  In
the case of `steady_states`, each row represents a detected steady
state; the index is the start time of the steady state; the first
column is the end time; and the second column is the mean power of the
steady state.

`appliance_estimates` is now a DataFrame (2D matrix) or Panel (3D matrix) where each row is a
time slice and columns are appliances.  The third dimension holds some combination of:
* estimated appliance state
* estimated appliance power consumption
* confidence

If you wanted, you could now output the appliance estimates as a CSV or HDF5 file:

```python
nilmtk.dataset.export_dataframe(test_building.appliance_estimates,
                                'appliance_estimates.h5')
```

### Plot standard set of performance metrics

```python
# If you want a simple way to plot and print scores on a
# standard suite of metrics then use:
fig = nilmtk.metrics.std_performance_metrics(test_building)
plt.show()

# If you want individual scores then:
score={}
for metric in ['f1_score', 'roc' ,'precision' ,'MNE']:
    score[metric]= nilmtk.metrics.run_metric(metric, test_building)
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

# DataSet loading and format conversion

`nilmtk.dataset`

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


