## Introduction

Swarming is a process that automatically determines the best model for a specific dataset. That is, the model which most accurately produces the expected output. This entails not only figuring out which components should go into the model (encoders, spatial pooler, temporal pooler, classifier, etc.), but also the parameter values to use for each component. 

When you run a swarm, you provide the following information:
* A dataset to optimize over (a .csv file containing the inputs and expected values).
* Which fields (columns) of the dataset to consider in the swarm and their datatypes.
* Whether or not you want to aggregate the input records before feeding them into the model (i.e. "aggregate into hourly records"). 
* The task you are trying to perform (i.e. "predict 4 steps in advance").
* An optional custom error metric to use for evaluating the effectiveness of the model. 

The output of the swarm is a an OPF (Online Prediction Framework) description.py text file which completely describes the components to use in the model and their parameters. This description.py file can then be instantiated in the OPF and run against any other dataset you wish. 



TODOs: 
* Need to mention that you have to install MySQL
* Explain the output files generated (model_0 directory, *.pkl, *report.csv, etc.)


