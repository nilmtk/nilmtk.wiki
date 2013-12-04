This page will describe the on-disk file formats used by NILMTK (a different wiki page will describe the in-memory data structures).

At this early stage, we expect the main NILM code will work with two or three representations (CSV, [HDF5](http://en.wikipedia.org/wiki/Hierarchical_Data_Format) and maybe MAT) of a data format which is a basically an extension of [REDD](http://redd.csail.mit.edu/)  It will probably be REDD plus some metadata.  (**should we call it REDD+ ?!?)  Perhaps [the extension of REDD used in Jack's dataset](https://github.com/JackKelly/rfm_ecomanager_logger/wiki/Data-format) would be a good start?**.

Our format will standardise:
* units (unix timestamp, Watts, Volts, etc)
* column names for aggregate data (e.g. 'aggregate_split0_apparent' or 'aggregate_phase3_active')
* appliance names (perhaps based on the HES appliance naming scheme?)

Converters will exist to get data from existing public NILM datasets and convert to REDD+.

Exporters will exist to get data out of NILMTK into REDD+ from multiple points in the pipeline.

# Attributes to describe in metadata

## For all power data

* which parameters are measured? (active? apparent? voltage?)
* sample rate (we can usually guess this from the data but sometimes it might be computationally easier and less ambiguous to put this into the metadata)
* timezone
* geo location
* **more**

## For appliance data

* appliance name
* appliance class
* appliance age
* **more**

