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

Each appliance is modelled using a subclass of `nilmtk.appliance.Appliance`.  Different `Disaggregator`s use different `Appliance` models.  For example, `MS_NALM` uses `ApplianceFSM` (Appliance Finite State Machine) which would represent each appliance state as a node in a `NetworkX` graphical model.

# Load aggregate data into a Pandas TimeSeries
aggregate = nilmtk.load('aggregate_test.h5') # can accept .h5 or .csv

# Remove insanely large values
aggregate = nilmtk.filter(aggregate, how='remove_insane')

# Disaggregate! ;)
appliance_estimates = disaggregator.disaggregate(aggregate_test)

# Or should we not bother with the above four lines and instead just do
# appliance_estimates = disaggregator.disaggregate('aggregate.h5') ?
# but that would give us less opportunity to pre-process.

# What data structure would we use for appliance_estimates?
# let’s go for a dataframe (matrix) where each row is a time slice and columns are appliances.
# Each element of this matrix would describe both:
#  * estimated appliance state
#  * estimated appliance power consumption

# Some Disaggregators will be capable of reporting confidences.  Retrieve this with:
confidences = disaggregator._confidences
# This will be a dataframe identical to the one returned by disaggregate() but where each
# element represents the confidence of the estimate.

# Plot standard set of performance metrics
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
