# Temporal Pooling

> The basic idea of temporal pooling is patterns that occur adjacent in time probably have a common underlying cause and therefore the brain forms a stable representation for a series of input patterns.

The current theory on temporal pooling is speculative and experimentation is being done on the ideas.

See Jeff's [New Ideas About Temporal Pooling](New-Ideas-About-Temporal-Pooling) from January 2014.

## Experiments

Experimentation is done in the [nupic.research](https://github.com/numenta/nupic.research) repository.

## Old Mechanism

The [old temporal memory](https://github.com/numenta/nupic/blob/42606c41a0ffb5f65afade90e9378af36c2f3230/nupic/research/TP.py#L149) pooling mechanism would extend connections further back in time. So well-learned patterns would predict multiple steps into the future at the same time. Combined with hierarchy, this would create stable representations over time. This idea has currently been abandoned in favor of ideas that seem to match the biology better.