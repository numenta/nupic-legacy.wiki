### Table of Contents
- [API Documentation](#api-documentation)
- [Guides](#guides)
- [Tutorials](#tutorials)
- [Code Examples](#code-examples)
- [Swarming](#swarming)

## NuPIC API Docs

| [NuPIC API Docs](http://numenta.org/docs/nupic/) | [NuPIC Core API Docs](http://numenta.org/docs/nupic.core/) |
| ---- | ---- |
| [![NuPIC API Docs](images/nupic-api-docs.png)](http://numenta.org/docs/nupic/) | [![NuPIC Core API Docs](images/nupic-core-api-docs.png)](http://numenta.org/docs/nupic.core/) |

## Guides

### [Beginner's Guide to NuPIC](http://www.youtube.com/watch?v=BCwOgbSSDM4)

[![Beginner's Guide to NuPIC](http://img.youtube.com/vi/BCwOgbSSDM4/hqdefault.jpg)](https://www.youtube.com/watch?v=BCwOgbSSDM4)

A detailed introduction to the components of NuPIC. Includes encoders, the spatial pooler, and swarming. Contains live code running in an iPython Notebook, which is included as a reference.

- [Slides](http://www.slideshare.net/numenta/beginners-guide-to-nupic)
- [iPython Notebook](http://nbviewer.ipython.org/github/numenta/nupic/blob/master/examples/NuPIC%20Walkthrough.ipynb)

## Tutorials

## Hot Gym

The "hot gym" sample application has been around for a long time, and was one of the first real-world applications of NuPIC that actually worked. The data used is real energy consumption data from a gym in Australia. It is aggregated hourly already, so the input CSV file simply contains a timestamp and float value for energy consumption during that hour.

This tutorial shows how to take that data file, create a [swarm](https://github.com/numenta/nupic/wiki/Running-Swarms) to find the best NuPIC Model parameters, then use those Model parameters to create a NuPIC Model and feed the data into it, getting 1-step-ahead predictions for each row of data being fed into NuPIC. Essentially, this example shows how NuPIC can predict the energy consumption of a building one hour into the future.

Following where the One Hot Gym Prediction Tutorial leaves off, this screencast and example app shows you how to convert to an anomaly detection model using the same data set.

| [One Hot Gym Prediction Tutorial](http://www.youtube.com/watch?v=S-0thrzOHTc) | [One Hot Gym Anomaly Tutorial](http://www.youtube.com/watch?v=1fU2Mw_l7ro) |
| ---- | ---- |
| [![One Hot Gym Prediction Tutorial](http://img.youtube.com/vi/S-0thrzOHTc/hqdefault.jpg)](http://www.youtube.com/watch?v=S-0thrzOHTc) | [![One Hot Gym Anomaly Tutorial](http://img.youtube.com/vi/1fU2Mw_l7ro/hqdefault.jpg)](http://www.youtube.com/watch?v=1fU2Mw_l7ro) |
| [Source Code & README](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/prediction/one_gym) | [Source Code & README](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/anomaly/one_gym) |

### [HTM Engine Traffic Tutorial](https://www.youtube.com/watch?v=lzJd_a6y6-E)

[![HTM Engine Traffic Tutorial](http://img.youtube.com/vi/lzJd_a6y6-E/hqdefault.jpg)](https://www.youtube.com/watch?v=lzJd_a6y6-E)

A walkthrough of the HTM Engine, which allows users to create and run hundreds of anomaly detection NuPIC models simultaneously, with an example application of New York City live traffic speeds.

**[Source Code & README](https://github.com/nupic-community/htmengine-traffic-tutorial)**

## Code Examples

-  [NuPIC Geospatial Tracking Tutorial](http://www.youtube.com/watch?v=M4dD9wCQLkA): This video describes the NuPIC Geospatial Tracking application and shows how it can be used to analyze GPS data. **[Source Code](https://github.com/numenta/nupic.geospatial)**
- [OPF](https://numenta.github.io/nupic/guides/opf.html) example processing [CPU Usage](https://github.com/numenta/nupic/tree/master/examples/opf/clients/cpu)
- [Spatial Pooling example](https://github.com/numenta/nupic/tree/master/examples/sp)
- [Temporal Memory example](https://github.com/numenta/nupic/blob/master/examples/tp/hello_tm.py)
- [text-based word classification](https://github.com/numenta/nupic/blob/master/examples/prediction/category_prediction/README.md)
- [audio processing](https://github.com/htm-community/nupic-example-code/tree/master/audiostream) (doesn't work well, but has potential)
- [Multiple Hierarchical Levels with Classifiers and Anomaly Detection](https://github.com/numenta/nupic/blob/master/examples/network/hierarchy_network_demo.py)
- [Other Projects Using NuPIC](https://discourse.numenta.org/t/nupic-projects/2147)

### Swarming Using Multiple Fields

Subutai Ahmad put together a [set of examples](https://github.com/subutai/nupic.subutai/tree/master/swarm_examples).  They demonstrate swarming for prediction and anomaly detection models. The example shows how to use swarming to select between multiple fields and the effect of noise. It uses the same sine wave dataset used in the sine wave tutorial above.

### Creating CSV Data Files

[NuPIC Input Data File Format](https://numenta.github.io/nupic/quick-start/example-data.html)

### Public Data

There are a myriad of free online [data sets](https://discourse.numenta.org/t/temporal-data-sets-for-htm/2146) that could be processed and used as input for NuPIC models.

### Tips and Tricks

- Put dates in increasing order - typically time should always be increasing for NuPIC.

- Format dates correctly - YYYY-MM-DD HH:MM:SS

- Specify date in the included fields attribute of the model parameters

- Specify min/max values for numerical data fields. Performance is usually a bit better with the min/max specified.

- For best accuracy, it is usually best to swarm for each prediction step individually as we have found that the parameters are slightly different for different prediction windows.  If you specify both 1 and 10, I believe the swarm will optimize for 1. In my experiments I did separate swarms for 1 step and 10 step prediction.  

## Swarming

[![Swarming in NuPIC](http://img.youtube.com/vi/xYPKjKQ4YZ0/hqdefault.jpg)](http://www.youtube.com/watch?v=xYPKjKQ4YZ0)

- [Running Swarms](https://numenta.github.io/nupic/guides/swarming/running.html)
- [Swarming Algorithm](https://numenta.github.io/nupic/guides/swarming/algorithm.html)

<table>
<tr>
  <td>
    <a href="Installing-and-Building-NuPIC"><strong>Installing and Building NuPIC</strong></a>
  </td>
  <td>
    <a href="Installing-and-Building-NuPIC"><img src="images/icons/left-arrow.png"/></a>
  </td>
  <td>
    <a href="Home"><img src="images/icons/home.png"/></a>
  </td>
  <td>
    <a href="Learning-NuPIC"><img src="images/icons/right-arrow.png"/></a>
  </td>
  <td>
    <a href="Learning-NuPIC"><strong>Learning NuPIC</strong></a>
  </td>
</tr>
</table>
