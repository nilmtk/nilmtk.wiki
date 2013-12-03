Matlab is popular in academic NILM research.  Lots of algorithms have already been implemented in Matlab.  So why not built our NILM toolkit in Matlab?

A lot has been written about the advantages of Python over Matlab. For example see Mikio Braun's Nov 2013 blog post: “[How Python became the language of choice for data science](http://blog.mikiobraun.de/2013/11/how-python-became-the-language-of-choice-for-data-science.html)”).  Others would go so far as to suggest that we should [abandon Matlab](http://abandonmatlab.wordpress.com/)!

Matlab is certainly viable for academic research but if we want our code to - one day - be usable in “real” deployments (either running on the back end of a web service; or perhaps running on a Raspberry Pi for an OpenEnergyMonitor deployment; or perhaps just running on a user's laptop laptop) then that favours Python over Matlab.

We will, however, aim to make it as easy as possible to use NILMTK within existing workflows written in other languages.  For example, we plan to allow users to easily get data into and out of our system using simple, well-defined CSV and HDF5 files; and to do so at many points in the processing path.