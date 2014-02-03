A list of development projects.  For example, each of these projects might make a good BSc or MSc Computing individual research project.

Before getting started on coding, please see our page on [development and coding stype](https://github.com/nilmtk/nilmtk/wiki/Development-and-coding-style)

* Implement a disaggregation algorithm.  e.g.:
  * build a disaggregation algorithm which does [approximate inference in a factorial (semi) hidden Markov model (F(S)HMM)](https://github.com/nilmtk/nilmtk/issues/78).
  * [implement Hart's NALM algorithms](https://github.com/nilmtk/nilmtk/issues/7):  it would be a great benchmark for the NILM research community. And it's an algorithm that *does work* fairly well and so having a stable implementation of Hart's work would allow nilmtk to be used in 'real' disaggregation scenarios like for OpenEnergyMonitor.
  * design and implement your own NILM algorithm (!)
  * implement any NILM algorithm from the literature 
* The [nilmtk appliance / aggregate simulator](https://github.com/nilmtk/nilmtk/issues/26)
* An HTML/JavaScript front-end (Nipun has already made great progress on this)
* compare the performance of one or more NILM algorithms as you change pre-processing:
  * sample rate
  * normalisation using voltage
  * using reactive power
  * sampling “sparsely” (like a Current Cost”) versus “full-wave” sampling
* [Environmental sensor aggregator & interpolator](https://github.com/nilmtk/nilmtk/issues/41): A web service which aggregates live, public, environmental sensor data (e.g. from Xively, national metoffices, smart phones etc).  Users would be able to query to service to ask “*give me \<measurement\> for \<geo location\> over \<time period\> at \<temporal resolution\>*”.  e.g. “*give me temperature for SE15 over the last month at hourly resolution*”.  The service would find the K nearest measurement stations to the target location (using [thingful.net](http://thingful.net/#)?) and then interpolate spatially and temporarily to produce the output the user wants.  The service would take data from as many heterogeneous sources as possible and handle dodgy input data. It might also use simple models to make the spatial and temporal interpolation vaguely smart.  
* a home 3d model simulator- visualise appliances turning on/off, activity in PIR, lights etc. 
* work on the design or content of [the energy-disaggregation.org wiki](http://jack-kelly.com/wiki_and_online_community_for_electricity_disaggregation) (which will be a Semantic Mediawiki for maintaining a database of appliance data, appliance metadata, NILM research etc)
* find and list useful power data from public data sharing sites like Xively etc
* create a database of appliances / meters for use with the nilmtk metadata
* tackle any open issue on [the issue queue](https://github.com/nilmtk/nilmtk/issues)!
