Welcome to the Non-Intrusive Load Monitoring ToolKit (nilmtk) wiki!

Please see [the list of pages in this wiki](https://github.com/nilmtk/nilmtk/wiki/_pages)

# Introduction to Non-Intrusive Load Monitoring

The ultimate aim of Non-Intrusive Load Monitoring (NILM) is to
 estimate the energy consumed by individual
appliances from just the whole-house aggregate meter signal.  
In other words, it produces an (estimated) itemised
energy bill using just a single, whole-house power meter.

This process is sometimes called:

* "non-intrusive load monitoring (NILM)"
* "non-intrusive appliance load monitoring (NALM or NIALM)"
* "electriciy disaggregation"
* "energy disaggregation"
* "smart meter disaggregation"

# Aims of nilmtk

nilmtk is primarily an aide for NILM researchers.  It is in its very earliest stages of development but,  
in time, the nilmtk may provide services such as:

* Convert many disparate [NILM datasets](http://blog.oliverparson.co.uk/2012/06/public-data-sets-for-nialm.html) into [a common, well-defined format](https://github.com/nilmtk/nilmtk/wiki/File-formats).
* Generate statistics for NILM datasets.  e.g.
  * correlations between appliances
  * correlations between appliances and weather etc...
* Provide a simple but powerful [API](https://github.com/nilmtk/nilmtk/wiki/API-design,-architecture-and-information-flow), modelled perhaps on [scikit-learn](http://scikit-learn.org/stable/)'s excellent API.
* Provide basic pre-processing steps like normalisation and calibration
* Implement several reference NILM algorithms. e.g.
  * Hart et al's MS_NALM and/or AS_NALM algorithms
  * Combinatorial Optimization
* Make it as easy as possible for researchers to implement and test new NILM algorithms
* Output the NILM appliance estimates as a standard file format for processing in other development environments (e.g. Matlab).
* Calculate and plot NILM metrics (F-measure, ROC, etc)
