## Introduction

Swarming is a process that can automatically determine the best model for a given dataset. By "best", we mean the model that most accurately produces the desired output. Swarming not only figures out which optional components should go into the model (encoders, spatial pooler, temporal pooler, classifier, etc.), but also the best parameter values to use for each one.

When you run a swarm, you provide the following information:
* A dataset to optimize over (a .csv file containing the inputs and expected output).
* Which fields (columns) of the dataset to consider as inputs and their datatypes.
* Whether or not you want to aggregate input records before feeding them into the model (i.e. "aggregate hourly").
* The task you are trying to perform (i.e. "predict 4 steps in advance").
* An optional custom error metric to use for evaluating the effectiveness of the model.

The output of the swarm is an OPF (Online Prediction Framework) description.py text file which completely describes the components to use in the model and their parameters. This description.py file can in turn be instantiated in the OPF and run against any other dataset you wish.


## Prerequisites

In order to find the best model as quickly as possible, swarming is able to leverage running across multiple processes at once. You can tell swarming how many processes to use on the command line. Depending on the machine you are running on (available cores and memory), this might be as low as 1 or as high as 32 on a high end machine. 

A MySQL database is used as part of the coordination logic between each of the worker processes, so swarming needs the credentials to a MySQL database in order to run. The default is to use a database hosted on "localhost", with a user name of "root" and an empty password (when you install MySQL for the first time on a machine, these are the default credentials). If you wish to use a different database instance, name or password, simply edit the "conf/default/nupic-default.xml" configuration file. 


## Example

To run a sample swarm, execute the following command line (assuming you are currently at the root of the nupic repo). This will launch a swarm using 4 worker processes:

    run_swarm.py examples/swarm/simple/search_def.json  --maxWorkers=4

As the swarm runs, you will see a bunch of progress messages printed to stdout. For example:
    <jobID: 1104> 44  models finished [success: 44; EOF: 44; stopped: 0; killed: 0; error: 0; orphaned: 0; unknown: 0]

Once it completes (for this particular example, about 30 seconds on a high-end laptop), it will print a summary message describing the best model found. For example:

    Best results on the optimization metric multiStepBestPredictions:multiStep:errorMetric='altMAPE':steps=[1]:window=1000:field=consumption (maximize=False):
    [18] Experiment _GrokModelInfo(jobID=1104, modelID=17507, status=completed, completionReason=eof, updateCounter=7, numRecords=25) (modelParams|sensorParams|encoders|timestamp_timeOfDay:radius_3.375.modelParams|clParams|alpha_0.075025.modelParams|tpParams|minThreshold_11.modelParams|tpParams|activationThreshold_15.modelParams|tpParams|pamLength_4.modelParams|sensorParams|encoders|_classifierInput|n_398.modelParams|inferenceType_NontemporalMultiStep.modelParams|spParams|synPermInactiveDec_0.07625):
        multiStepBestPredictions:multiStep:errorMetric='altMAPE':steps=[1]:window=1000:field=consumption:    25.1044742329

    Total number of Records processed: 1625

    Total wall time for all models: 100

    Generating description files for top 1 models...
    Generating description file for model 17507 at      /Users/me/Projects/Numenta/nupic/examples/swarm/simple/model_0

    Report csv saved in /Users/me/Projects/Numenta/nupic/examples/swarm/simple/search_def_Report.csv
    Elapsed time (h:mm:ss): 0:00:33

In addition to the information printed to stdout, run_swarm also generates the following files in examples/swarm/simple:
* model_0/description.py: This is an OPF description file which completely describes the best model found. This description file can be run using OpfRunExperiment.py
* model_0/params.csv: A csv file containing the parameter values chosen for this best model. 
* search_def_Report.csv: This is a spreadsheet that lists each of the models that were evaluated as part of the swarm. For each model, it has the parameters that were used and the results that that model generated on each of the error metrics. 

## Specifying a swarm

There are two major pieces of input required to run a swarm: a text file that describes the type of model to create and some meta information about the data



TODOs:
* Need to mention that you have to install MySQL
* Explain the output files generated (model_0 directory, *.pkl, *report.csv, etc.)

