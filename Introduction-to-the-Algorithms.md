- There’s a simple example of using the temporal pooler directly here:
 - [hello_tp.py](https://github.com/numenta/nupic/blob/master/examples/tp/hello_tp.py)

- Here is an example of using the spatial pooler directly: 
 - [spviewer](https://github.com/iandanforth/spviewer)

- Kevin is also working on a simple example of using the spatial pooler. 
 - The issue with the conversation is here: [issues/654](https://github.com/numenta/nupic/issues/654)
 - His current working code is here: [helloworld.py](https://github.com/lonesword/nupichelloworld/blob/master/helloworld.py)

- For doing classification, take a look at:
 - [KNNClassifier.py -- LINK BROKEN](https://github.com/numenta/nupic/blob/master/py/nupic/algorithms/KNNClassifier.py)
 - [classifier examples -- LINK BROKEN](https://github.com/numenta/nupic/blob/master/tests/integration/py2/nupic/algorithms/knn_classifier_test/)

- The hotgym client is probably the easiest one to use if you want an end to end system.
 - [opf clients](https://github.com/numenta/nupic/tree/master/examples/opf/clients)

- The python implementations of the algorithms are here if you want to directly modify them:
 - [spatial_pooler.py](https://github.com/numenta/nupic/blob/master/py/nupic/research/spatial_pooler.py)
 - [TP.py](https://github.com/numenta/nupic/blob/master/py/nupic/research/TP.py)