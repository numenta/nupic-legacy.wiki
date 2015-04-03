Serialization is an important part of NuPIC.  Saving trained models is important for sharing in the community and also for many potential applications.  The important aspects are:

* Speed - we want to be able to save to and load from disk as fast as possible.
* Durability - a model should be completely identical after deserialization to the model that was saved. In some cases there are data structures in memory for optimization purposes that do not need to be included in the serialized state. This is OK but the behavior of the pre- and post-serialized instances should be identical.
* Compatibility - we want a format that is easy to maintain as it evolves (old saved models should still be able to be loaded) and works across languages.

## New Format - Cap'n Proto

The new format uses [Cap'n Proto](http://kentonv.github.io/capnproto/). It is usually implemented in `read` and `write` methods. These methods should primarily be implemented so they take `Reader` or `Builder` instances are arguments but can additionally be implemented to take iostreams (C++) or file objects (Python). It is currently integrated but is not yet implemented for all algorithm components (#1449).

### Schema

Cap'n Proto requires data formats be specified in `.capnp` files. These should be placed in `$NUPIC_CORE/src/nupic/proto/` (for C++ or shared files) or `$NUPIC/nupic/proto/` (for Python-only files). The `nupic.core` versions will be included in the `nupic` build at `$NUPIC/nupic/bindings/proto/`. And to aid portability, imports in nupic.core should be relative.

See details on writing schema in the [Cap'n Proto documentation](http://kentonv.github.io/capnproto/language.html).

### Conventions

Please append schema names with `Proto` (like `SpatialPoolerProto`). There is an issue limiting our ability to wrap generated C++ code in namespaces so it is important to append with `Proto` to avoid collisions. The schema files should generally be named the same as the primary schema in the file.

Also pay attention to data types. You may need to explicitly cast values when deserializing in Python.

### Sample Integrations

- [C++ Spatial Pooler](https://github.com/numenta/nupic.core/pull/248)
- [Python Spatial Pooler](https://github.com/numenta/nupic/pull/1837)

## Current/Old Custom Format

The current format is implementation-specific. It uses a combination of Python pickling (cPickle module) and direct file writing in C++. Models using different implementations of the classifier or other components will not have the same serialization format and can only be deserialized into the same implementation. This format is usually implemented in `save` and `load` methods. We hope to deprecate this method in early 2015.