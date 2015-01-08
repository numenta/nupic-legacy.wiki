# General FAQ

- [Where can I ask for help?](#where-can-i-ask-for-help)
- [I am having build problems!](#i-am-having-build-problems)
- [Are there any CLA visualization tools?](#are-there-any-cla-visualization-tools)

# Technical FAQ

- [Can I save and restore models?](#can-i-save-and-restore-models)
- [Can I disable learning?](#can-i-disable-learning)

# Build FAQ

- [`python setup.py develop` fails because of missing capnp include](#python-setup-py-develop-fails-because-of-missing-capnp-include)

* * *

## General FAQ

### Where can I ask for help?

Our mailing lists are the best place to ask for help. We have three mailing lists described on our [mailing list page](http://numenta.org/lists): **nupic-discuss**, **nupic-theory**, and **nupic-hackers**. 

- For questions about **building, installing, and running NuPIC**, please use the [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org) list. 
- For general questions about the CLA, the ideas within [On Intelligence](http://www.amazon.com/Intelligence-Jeff-Hawkins/dp/0805078533/ref=sr_1_1), HTM, and other **theoretical questions**, please use the [nupic-theory](http://lists.numenta.org/mailman/listinfo/nupic-theory_lists.numenta.org) list.
- For questions about **contributing** to NuPIC, **bug reports**, or **feature requests**, please email [nupic-hackers](http://lists.numenta.org/mailman/listinfo/nupic-hackers_lists.numenta.org).

### I am having build problems!

Please refer to [Installing and Building NuPIC](Installing-and-Building-NuPIC), then check out the [Build FAQ](Build-FAQ).

### Are there any CLA visualization tools?

[Yes](https://github.com/numenta/nupic/wiki/Learning-NuPIC#visualization-tools).

## Technical FAQ

### Can I save and restore models?

Yes. The [Model](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html) object has methods for saving and loading models to/from disk: 

- [save](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#aba0970ece8740693d3b82e656500a9c0)
- [load](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#a34b4d3a01c4a6233a80fcbda3ba28c7f)

The [ModelFactory](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1modelfactory_1_1_model_factory.html) also has a [loadFromCheckpoint](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1modelfactory_1_1_model_factory.html#a73b1a13824e1990bd42deb288a594583) function. 

### Can I disable learning?

Yes, with the [Model.disableLearning](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#ae3efe32f87f56e9fd3edfb499b87263f). When learning is disabled, the model's representation of the data is not changed as it sees new patterns. You can enable learning with [Model.enableLearning](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html#af9756982485e3d520db6b1c99f4d1e39).

# Build FAQ

### `python setup.py develop` fails because of missing capnp include

See <https://github.com/numenta/nupic/issues/1719>.