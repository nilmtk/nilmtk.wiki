We ultimately plan to build a simulator, primarily for testing NILM algorithms.  This is unlikely to be ready for the first release.

This page just lists some notes and ideas.

Creating a simulator ( A GUI for people to drag and drop appliances at specific times). They can test with all possible combinations of frequency, multiple appliance on at same time, different types of appliance, etc. 

Jack: I really like this idea.  I wonder if, for the first design iteration, we build a simulator which takes a simple text script as its input.. and then, for a later design iteration, we can build a nice GUI for creating these text scripts.  Text scripts would allow researchers to share their “scenarios”.  As well as taking a text script, it could also sample randomly from the probability distributions of time-of-use of each appliance that we calculate from real datasets, so it can automatically create an endless stream of realistic simulations?!

If we want to go down the route of trying to simulate appliances themselves (rather than stitching together appliance waveforms) then Dr Mark Bilton's PhD thesis might be of interest... he built a simulator for appliances: http://www.mendeley.com/c/6313531404/g/3295941/bilton-2011-electricity-demand-measurement-modelling-and-management-of-uk-homes/

Here's the Barker et al paper that Nipun mentioned: "Empirical Characterization and Modeling of Electrical Loads in Smart Homes". http://lass.cs.umass.edu/papers/pdf/igcc13-model.pdf

