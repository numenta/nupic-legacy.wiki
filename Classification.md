## Introduction

If you have a dataset that does not have temporal sequences in it, you can tell nupic to create a "spatial classification" model for it. Here we are using the term "spatial" to mean that all of the information required to produce an output at time 't' is present at time 't' and no historical data is required. 

As an example, let's say you wanted to create a model that, given attributes of an item in the grocery store, outputs the item name. You could construct the records for this dataset as follows:

    packaging, height, weight, category  
    glass, 6, 16, "salad dressing"  
    cardboard, 12, 16, "cereal"  
    plastic, 12, 64, "milk"  
    plastic, 8, 16, "salad dressing"  
    ...

Here, the category column is what the model should output given the data in all the other columns. In contrast to a temporal problem, the data in record N-1 (or N-2, N-3, etc.) has no bearing on what the model should output at record N. 

## Creating a spatial classification model using the OPF

See the examples/opf/experiments/spatial_classification directory for some examples of OPF spatial classification experiments. 

There are two important aspects in the description.py file that identify a spatial classification experiment from a temporal prediction experiment. 
1. The config['modelParams']['inferenceType'] will be 'NontemporalClassification' (in a temporal prediction experiment it will typically be 'TemporalMultistep') 
2. The config['modelparams']['clParams']['steps'] will be 0. 
