1) There’s a simple example of using the temporal pooler directly here:

https://github.com/numenta/nupic/blob/master/examples/tp/hello_tp.py

2) Kevin is also working on a simple example of using the spatial pooler. The issue with the conversation is here:

https://github.com/numenta/nupic/issues/654

and his current working code is here:

https://github.com/lonesword/nupichelloworld/blob/master/helloworld.py

3) The hotgym client is probably the easiest one to use if you want an end to end system.

https://github.com/numenta/nupic/tree/master/examples/opf/clients

4) The python implementations of the algorithms are here if you want to directly modify them:

https://github.com/numenta/nupic/blob/master/py/nupic/research/spatial_pooler.py
https://github.com/numenta/nupic/blob/master/py/nupic/research/TP.py
