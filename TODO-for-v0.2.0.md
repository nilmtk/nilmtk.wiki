* Get Travis working for v0.2.0
* Modify EnergyNode so it does the right thing when 'cumulative' is set
* Write tests for EnergyNode which actually test that it's getting its sums correct!
* Test requirement checking in Pipeline (build a simple pipeline with a few nodes which add postconditions and make sure it does the right thing!)
* Implement a test pre-processing filter (e.g. bookend_gaps_with_zeros)
* Implement some functions in Meter class that make use of Pipeline (to make sure the basic design works)
* Implement a MVP of a Pipeline node for writing data back to disk.
* Load one complete dataset, with metadata (probably REDD or UK-DALE)
* Build and test Appliance, Building, ApplianceGroup etc... build code to select Appliances based on metadata