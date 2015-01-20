[Back to Main FAQ](FAQ)

- [Can I save and restore models?](#can-i-save-and-restore-models)
- [Can I disable learning?](#can-i-disable-learning)
- [Are there any CLA visualization tools?](#are-there-any-cla-visualization-tools)
- [Swarming runs for long time and does not complete](#swarming runs for long time and does not complete)
* * *

### Can I save and restore models?

Yes. The [Model](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html) object has methods for saving and loading models to/from disk: 

- [save](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#aba0970ece8740693d3b82e656500a9c0)
- [load](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#a34b4d3a01c4a6233a80fcbda3ba28c7f)

The [ModelFactory](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1modelfactory_1_1_model_factory.html) also has a [loadFromCheckpoint](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1modelfactory_1_1_model_factory.html#a73b1a13824e1990bd42deb288a594583) function. 

### Can I disable learning?

Yes, with the [Model.disableLearning](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#ae3efe32f87f56e9fd3edfb499b87263f). When learning is disabled, the model's representation of the data is not changed as it sees new patterns. You can enable learning with [Model.enableLearning](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#af9756982485e3d520db6b1c99f4d1e39).

### Are there any CLA visualization tools?

[Yes](https://github.com/numenta/nupic/wiki/Learning-NuPIC#visualization-tools).


### Swarming runs for long time and does not complete
This happens when the iteration count parameter in the swarm description is not set.
- Look for the swarm_description.py file.
- Look for the parameter "iterationCount": -1,"
- Change this to "iterationCount": 1000,"
- re-run the swarm