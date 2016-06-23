See the [CLA white paper](http://numenta.org/resources/HTM_CorticalLearningAlgorithms.pdf) for information on the temporal memory. There is a code example for using the temporal memory directly in `$NUPIC/examples/tp/hello_tp.py`.

- [Current production version](https://github.com/numenta/nupic/blob/7b89abe8646c876e70de8efb432186535b6e8102/nupic/research/TP10X2.py)
- [Current research/theory version](https://github.com/numenta/nupic/blob/master/nupic/research/temporal_memory.py) - this is closer to the white paper and what we are using as the base for our current sensorimotor and temporal pooling research work

## Differences Between White Paper and Implementation

__TODO__

## Temporal Pooling

See [Temporal Pooling](Temporal-Pooling)

## Extended Temporal Memory

Extended Temporal Memory (ETM), currently implemented in nupic.research, adds an improvement to regular Temporal Memory (TM), enabling learning a layer to learn from external activation, through apical dendritic segments. These external activations are typically used for feedback from high regions or external motor efference copy.

Learning through apical dendrites is done in a very similar manner as through distal segments, using Hebbian learning rules on synapse permanences, which are either reinforced or decremented depending on whether the presynaptic and postsynaptic cells fired simultaneously.

The inhibitory mechanism is extended to apical activations, using the following rules. A neuron will _not_ become active if one of the following is true:
* it is not receiving feed-forward input on its proximal segment
* it is not receiving lateral input on a distal segment and another neuron in the same column is receiving lateral input
* it is not receiving external input on an apical segment and another neuron in the same column is receiving lateral and external input.

Otherwise the neuron will be activated.
 
## Quiz

Read the [HTM White Paper](http://numenta.org/resources/HTM_CorticalLearningAlgorithms.pdf) first!

[Temporal Memory Quiz](Temporal-Memory-Quiz)

## History

TODO: add information on the historical evolution and experiments with the TM.

| When | What |
| ---- | ---- |
| ??? | Backtracking |
| ??? | Sequence Resets |