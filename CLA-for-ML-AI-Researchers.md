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

#### Boosting
**TODO**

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

#### Duty Cycle
**TODO**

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

#### Potential Synapse (Pool)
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



    inputDimensions:      A number, list or numpy array representing the 
                          dimensions of the input vector. Format is [height, 
                          width, depth, ...], where each value represents the 
                          size of the dimension. For a topology of one dimesion 
                          with 100 inputs use 100, or [100]. For a two 
                          dimensional topology of 10x5 use [10,5]
    columnDimensions:     A number, list or numpy array representing the 
                          dimensions of the columns in the region. Format is 
                          [height, width, depth, ...], where each value 
                          represents the size of the dimension. For a topology 
                          of one dimesion with 2000 columns use 2000, or 
                          [2000]. For a three dimensional topology of 32x64x16 
                          use [32, 64, 16]. 
    potentialRadius:      This parameter determines the extent of the input 
                          that each column can potentially be connected to. 
                          This can be thought of as the input bits that
                          are visible to each column, or a 'receptiveField' of 
                          the field of vision. A large enough value will result 
                          in the 'global coverage', meaning that each column 
                          can potentially be connected to every input bit. This 
                          parameter defines a square (or hyper square) area: a 
                          column will have a max square potential pool with 
                          sides of length 2 * potentialRadius + 1. 
    potentialPct:         The percent of the inputs, within a column's
                          potential radius, that a column can be connected to. 
                          If set to 1, the column will be connected to every 
                          input within its potential radius. This parameter is 
                          used to give each column a unique potential pool when 
                          a large potentialRadius causes overlap between the 
                          columns. At initialization time we choose 
                          ((2*potentialRadius + 1)^(# inputDimensions) * 
                          potentialPct) input bits to comprise the column's
                          potential pool.
    globalInhibition:     If true, then during inhibition phase the winning 
                          columns are selected as the most active columns from 
                          the region as a whole. Otherwise, the winning columns 
                          are selected with resepct to their local 
                          neighborhoods. using global inhibition boosts 
                          performance x60.
    localAreaDensity:     The desired density of active columns within a local
                          inhibition area (the size of which is set by the
                          internally calculated inhibitionRadius, which is in
                          turn determined from the average size of the 
                          connected potential pools of all columns). The 
                          inhibition logic will insure that at most N columns 
                          remain ON within a local inhibition area, where N = 
                          localAreaDensity * (total number of columns in 
                          inhibition area).
    numActivePerInhArea:  An alternate way to control the density of the active
                          columns. If numActivePerInhArea is specified then
                          localAreaDensity must less than 0, and vice versa. 
                          When using numActivePerInhArea, the inhibition logic 
                          will insure that at most 'numActivePerInhArea' 
                          columns remain ON within a local inhibition area (the 
                          size of which is set by the internally calculated
                          inhibitionRadius, which is in turn determined from 
                          the average size of the connected receptive fields of 
                          all columns). When using this method, as columns 
                          learn and grow their effective receptive fields, the
                          inhibitionRadius will grow, and hence the net density
                          of the active columns will *decrease*. This is in
                          contrast to the localAreaDensity method, which keeps
                          the density of active columns the same regardless of
                          the size of their receptive fields.
    stimulusThreshold:    This is a number specifying the minimum number of
                          synapses that must be on in order for a columns to
                          turn ON. The purpose of this is to prevent noise 
                          input from activating columns. Specified as a percent 
                          of a fully grown synapse.
    synPermInactiveDec:   The amount by which an inactive synapse is 
                          decremented in each round. Specified as a percent of 
                          a fully grown synapse.
    synPermActiveInc:     The amount by which an active synapse is incremented 
                          in each round. Specified as a percent of a
                          fully grown synapse.
    synPermActiveSharedDec: The amount by which to decrease the permanence of 
                          an active synapse which is connected to another 
                          column that is active at the same time. Specified as 
                          a percent of a fully grown synapse.
    synPermOrphanDec:     The amount by which to decrease the permanence of an 
                          active synapse on a column which has high overlap 
                          with the input, but was inhibited (an "orphan" 
                          column).
    synPermConnected:     The default connected threshold. Any synapse whose
                          permanence value is above the connected threshold is
                          a "connected synapse", meaning it can contribute to
                          the cell's firing.
    minPctOvlerapDutyCycle: A number between 0 and 1.0, used to set a floor on
                          how often a column should have at least
                          stimulusThreshold active inputs. Periodically, each
                          column looks at the overlap duty cycle of
                          all other column within its inhibition radius and 
                          sets its own internal minimal acceptable duty cycle 
                          to: minPctDutyCycleBeforeInh * max(other columns' 
                          duty cycles).
                          On each iteration, any column whose overlap duty 
                          cycle falls below this computed value will  get
                          all of its permanence values boosted up by
                          synPermActiveInc. Raising all permanences in response
                          to a sub-par duty cycle before  inhibition allows a
                          cell to search for new inputs when either its
                          previously learned inputs are no longer ever active,
                          or when the vast majority of them have been 
                          "hijacked" by other columns.
    minPctActiveDutyCycle: A number between 0 and 1.0, used to set a floor on
                          how often a column should be activate.
                          Periodically, each column looks at the activity duty 
                          cycle of all other columns within its inhibition 
                          radius and sets its own internal minimal acceptable 
                          duty cycle to:
                            minPctDutyCycleAfterInh *
                            max(other columns' duty cycles).
                          On each iteration, any column whose duty cycle after
                          inhibition falls below this computed value will get
                          its internal boost factor increased.
    dutyCyclePeriod:      The period used to calculate duty cycles. Higher
                          values make it take longer to respond to changes in
                          boost or synPerConnectedCell. Shorter values make it
                          more unstable and likely to oscillate.

#### Machine Learning/AI Ideas and CLA

:::::::::::::::::::::::::::::::::::META::::::::::::::::::::::::::::::::::

What should go in this area?

This is a glossary of common ML/AI terms and strategies. If you are knowledgable about a particular ML/AI topic and want to see how it is applied/implemented in/relates to CLA, it should be added below.

Basic terms should also be listed.

For each term:
* There should be a very brief definition of the term. (The assumption is that readers will be familiar with these terms, however there can be several ways a given term is used so this is a great place to disambiguate)
* Similar terms or strategies in CLA should be discussed.
    * Links to NuPIC documentation, or code that explore this idea further.
* If this idea is NOT IMPLEMENTED in CLA. Note that explicitly.
* If this idea is NOT APPLICABLE to CLA. Note that explicitly.

:::::::::::::::::::::::::::::::::::END - META:::::::::::::::::::::::::::

Dimension
**TODO**

Feature
**TODO**

Feature vector
**TODO**

Hidden Layer
**TODO**

Model
**TODO**

Output Layer
**TODO**

Semi-Supervised learning

Supervised Learning
**TODO**

Unit
**TODO**

Unsupervised Learning
**TODO**
