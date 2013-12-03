[scikit-learn](http://scikit-learn.org/stable/)'s API is a lovely model to try to emulate.

We should read [Buitinck et al 2013](http://dtai.cs.kuleuven.be/lml/papers/lml2013_api_sklearn.pdf) from Scikit-Learn and see how we can write our codebase on similar lines. Another article to read is Daoud Clarke's blog post "[Why I Love Scikit-Learn](http://daoudclarke.github.io/machine%20learning%20in%20practice/2013/09/18/why-i-love-scikit-learn/)". Everything fits beautifully into the pipeline:

1. Load dataset
2. Preprocess: Feature extraction, Filter ,etc
3. Divide into test/train; Cross Validation
4. Train
5. Test
6. Score

# Pre-processing

Supplied by one-line call to Pandas (although we may want to wrap these?):

* downsample (either by averaging multiple samples or throwing away unneeded data to simulate the way some home energy monitors sample!)
* smooth
* remove “insane” values

Supplied by NILMTK:

* [calibration](https://github.com/nilmtk/nilmtk/issues/1)
* [normalisation using voltage](https://github.com/nilmtk/nilmtk/issues/2) (as per Hart 1992)
* [contiguous time slices](https://github.com/nilmtk/nilmtk/issues/3)
* [mains data with greater than x% available in appliance stream as well](https://github.com/nilmtk/nilmtk/issues/4). Interesting to know how different approaches fare when say only top 2 loads were instrumented (more scalable and realistic) v/s when everything is instrumented (more lab like)


... more to add from Google Doc...