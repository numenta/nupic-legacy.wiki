### Introduction

The Cortical Learning Algorithm (CLA) was developed largely in isolation from the traditional Machine Learning and Artificial Intelligence communities. This document should help members of those communities understand CLA as well as give CLA enthusiasts a reference back into the traditional literature.

Specifically this document has three goals:

1. Bridge the terminology gap between CLA and other approaches.
2. Highlight novel components of CLA researchers might integrate into their work. 
3. Highlight ideas from conventional approaches that CLA developers might want to use to extend CLA.

### CLA

:::::::::::::::::::::::::::::::::::META::::::::::::::::::::::::::::::::::

This should be a short, high level description of CLA using mainline terminology. This description should be accurate, but is intended to provide a context for ML/AI researchers who want to dive into the specifics of CLA.

:::::::::::::::::::::::::::::::::::END - META:::::::::::::::::::::::::::

**TODO - LAST**


#### CLA Glossary

:::::::::::::::::::::::::::::::::::META::::::::::::::::::::::::::::::::::

What should go in this area?

This is a re-write of the CLA Whitepaper Glossary (plus any other terms/concepts we want to highlight) where the explanations are targeted at ML/AI researchers.

Terms, concepts and strategies that appear in CLA documentation, presentations, or code should be listed here.

For each term:
* Similar terms or strategies in the traditional community should be briefly discussed.
    * Citations for descriptions of ML/AI terms. e.g. Links to scholarly articles or wikipedia articles.
* The distinction between the CLA term and the traditional term should be carefully noted.
* Links to NuPIC documentation, or code that explore this idea further.

:::::::::::::::::::::::::::::::::::END - META:::::::::::::::::::::::::::

#### Active State
**TODO** a state in which Cells are active due to Feed-Forward input

#### Bottom-Up
**TODO** synonym to Feed-Forward

#### Cells
**TODO** HTM equivalent of a Neuron

Cells are organized into columns in HTM regions.

#### Coincident Activity
**TODO** two or more Cells are active at the same time

#### Column
**TODO** a group of one or more Cells that function as a unit 
in an HTM Region

Cells within a column represent the same feed-forward input, but in different contexts.

#### Dendrite Segment
**TODO** a unit of integration of Synapses associated with Cells and Columns

HTMs have two different types of dendrite segments.  One is associated with lateral connections to a cell.  When the number of active synapses on the dendrite segment exceeds a threshold, the associated cell enters the predictive state.  The other is associated with feed-forward connections to a column.  The number of active synapses is summed to generate the feed-forward activation of a column.

#### Desired Density
**TODO** desired percentage of Columns active due to Feed-Forward input to a Region 

The percentage only applies within a radius that varies based on the fan-out of feed-forward inputs.  It is “desired” because the percentage varies some based on the particular input.

#### Feed-Forward
**TODO** moving in a direction away from an input, or from a lower Level to a higher Level in a Hierarchy (sometimes called Bottom-Up)

#### Feedback
**TODO** moving in a direction towards an input, or from a higher Level to a lower level in a Hierarchy (sometimes called Top-Down)

#### First Order Prediction
**TODO** a prediction based only on the current input and not on the prior inputs – compare to Variable Order Prediction

#### Hierarchical Temporal Memory (HTM)
**TODO** a technology that replicates some of the structural and 
algorithmic functions of the neocortex

#### Hierarchy
**TODO** a network of connected elements where the connections between the elements are uniquely identified as Feed-Forward or Feedback

#### HTM Cortical Learning Algorithms
**TODO** the suite of functions for Spatial Pooling, Temporal 
Pooling, and learning and forgetting that comprise an HTM Region, also referred to as HTM Learning Algorithms

#### HTM Network
**TODO** a Hierarchy of HTM Regions

#### HTM Region
**TODO** the main unit of memory and Prediction in an HTM

An HTM region is comprised of a layer of highly interconnected cells arranged in columns.  An HTM region today has a single layer of cells, whereas in the neocortex (and ultimately in HTM), a region will have multiple layers of cells.  When referred to in the context of it’s position in a hierarchy, a region may be referred to as a level.

#### Inference
**TODO** recognizing a spatial and temporal input pattern as similar to previously learned patterns

#### Inhibition Radius
**TODO** defines the area around a Column that it actively inhibits

#### Lateral Connections
**TODO** connections between Cells within the same Region

#### Level
**TODO** an HTM Region in the context of the Hierarchy

#### Neuron
**TODO** an information processing Cell in the brain 

In this document, we use the word neuron specifically when referring to biological cells, and “cell” when referring to the HTM unit of computation.

#### Permanence
**TODO** a scalar value which indicates the connection state of a Potential Synapse

A permanence value below a threshold indicates the synapse is not formed.  A permanence value above the threshold indicates the synapse is valid.  Learning in an HTM region is accomplished by modifying permanence values of potential synapses.

#### Potential Synapse
**TODO** the subset of all Cells that could potentially form Synapses with a particular Dendrite Segment

Only a subset of potential synapses will be valid synapses at any time based on their permanence value.

#### Prediction
**TODO** activating Cells (into a predictive state) that will likely become active in the near future due to Feed-Forward input

An HTM region often predicts many possible future inputs at the same time.

#### Receptive Field
**TODO** the set of inputs to which a Column or Cell is connected
 
If the input to an HTM region is organized as a 2D array of bits, then the receptive field can be expressed as a radius within the input space.

#### Sensor
**TODO** a source of inputs for an HTM Network

#### Sparse Distributed Representation
**TODO** representation comprised of many bits in which a small percentage are active and where no single bit is sufficient to convey meaning 

#### Spatial Pooler
**TODO**

#### Spatial Pooling
**TODO** the process of forming a sparse distributed representation of an input 

One of the properties of spatial pooling is that overlapping input patterns map to the same sparse distributed representation.

#### Sub-Sampling
**TODO** recognizing a large distributed pattern by matching only a small subset of the active bits in the large pattern

#### Synapse
**TODO** connection between Cells formed while learning

#### Temporal Pooler
**TODO**

#### Temporal Pooling
**TODO** the process of forming a representation of a sequence of input patterns where the resulting representation is more stable than the input

#### Top-Down
**TODO** synonym for Feedback

#### Variable Order Prediction
**TODO** a prediction based on varying amounts of prior context – compare to First Order Prediction

It is called “variable” because the memory to maintain prior context is allocated as needed.  Thus a memory system that implements variable order prediction can use context going way back in time without requiring exponential amounts of memory.

#### Machine Learning/AI Ideas and CLA

:::::::::::::::::::::::::::::::::::META::::::::::::::::::::::::::::::::::

What should go in this area?

This is a glossary of common ML/AI terms and strategies. Researchers should be able to see if and how these ideas appear in NuPIC by reading through this glossary.

For each term:
* There should be a very brief definition of the term. (The assumption is that readers will be familiar with these terms, however there can be several ways a given term is used so this is a great place to disambiguate)
* Similar terms or strategies in CLA should be discussed.
    * Links to NuPIC documentation, or code that explore this idea further.
* If this idea is NOT IMPLEMENTED in CLA. Note that explicitly.
* If this idea is NOT APPLICABLE to CLA. Note that explicitly.

:::::::::::::::::::::::::::::::::::END - META:::::::::::::::::::::::::::


Association learning
**TODO**

Attribute (field, variable, feature)
**TODO**

  Categorical
  **TODO**

  Continuous (quantitative)
  **TODO**

Classifier
**TODO**

Coverage
**TODO**

Cross-validation
**TODO**

Data set
**TODO**

Dimension
**TODO**
An attribute or several attributes that together describe a property. For example, a geographical dimension might consist of three attributes: country, state, city. A time dimension might include 5 attributes: year, month, day, hour, minute.

Feature
See Attribute.

Feature vector (record, tuple)
**TODO**
A list of features describing an instance.

Field
See Attribute.

i.i.d. sample
A set of independent and identically distributed instances.

Inducer / induction algorithm
**TODO**
An algorithm that takes as input specific instances and produces a model that generalizes beyond these instances.

Instance (example, case, record)
**TODO**
A single object of the world from which a model will be learned, or on which a model will be used (e.g., for prediction). In most machine learning work, instances are described by feature vectors; some work uses more complex representations (e.g., containing relations between instances or between parts of instances).

Missing value
**TODO**
The value for an attribute is not known or does not exist. There are several possible reasons for a value to be missing, such as: it was not measured; there was an instrument malfunction; the attribute does not apply, or the attribute's value cannot be known. Some algorithms have problems dealing with missing values.

Model
**TODO**
A structure and corresponding interpretation that summarizes or partially summarizes a set of data, for description or prediction. Most inductive algorithms generate models that can then be used as classifiers, as regressors, as patterns for human consumption, and/or as input to subsequent stages of the KDD process.

Model deployment
**TODO**
The use of a learned model. Model deployment usually denotes applying the model to real data.

Record
see Feature vector.

Regressor
**TODO**
A mapping from unlabeled instances to a value within a predefined metric space (e.g., a continuous range).

Schema
**TODO**
A description of a data set's attributes and their properties.

Supervised learning
**TODO**
Techniques used to learn the relationship between independent attributes and a designated dependent attribute (the label). Most induction algorithms fall into the supervised learning category.

Unsupervised learning
**TODO**
Learning techniques that group instances without a pre-specified dependent attribute. Clustering algorithms are usually unsupervised.