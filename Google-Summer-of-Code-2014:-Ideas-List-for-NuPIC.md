This is a list of ideas for projects students could attempt with NuPIC for [Google Summer of Code 2014](http://www.google-melange.com/gsoc/homepage/google/gsoc2014).

### C++ Client for [`nupic.core`](https://github.com/numenta/nupic.core)

#### Description

Create a C++ client that uses the `nupic.core` API. The client should provide some usability enhancements for specific use-cases like streaming data from files and printing predictions to stdout or plotting them.

#### Expected Outcome

A repository on Github called `nupic.c++` that contains the basic client with instructions for usage and documented code.

#### Knowledge Prerequisite
- C++
- Read [CLA White Paper](http://numenta.org/cla-white-paper.html)

### Create a language binding for [`nupic.core`](https://github.com/numenta/nupic.core)

> TODO: Add description.

#### Expected Outcome

> TODO

#### Knowledge Prerequisite

> TODO

### Create a new client library for [`nupic.core`](https://github.com/numenta/nupic.core)

> TODO: Add description.

#### Expected Outcome

> TODO

#### Knowledge Prerequisite

> TODO

### Implement the [new temporal pooling](https://github.com/numenta/nupic/wiki/New-Ideas-About-Temporal-Pooling) and apply the modified Nupic to action recognition in videos

Action recognition in videos is a very difficult problem in computer vision and machine learning. Some of the reasons are that the current state-of-the-art approaches are unable to make use of the sequential structures of videos as well as none has the support for temporal pooling. Nupic with temporal pooling support does have the potential to overcome those two challenges.

#### Expected Outcome

If temporal pooling works, Nupic should be able to achieve better results than the current state-of-the-art.

#### Knowledge Prerequisite

- C++
- Computer vision
- Machine Learning
- Read (and understand) [CLA White Paper](http://numenta.org/cla-white-paper.html)
- Read (and understand) [new temporal pooling](https://github.com/numenta/nupic/wiki/New-Ideas-About-Temporal-Pooling)