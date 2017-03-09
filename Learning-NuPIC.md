The NuPIC source code is used by Numenta as a part of a commercial product development. Because of this, it is no longer a “pure” implementation of the HTM algorithms. We have made optimizations, added tweaks, and taken some short cuts to improve performance. For those interested in studying and characterizing a purer form of the HTM, please be aware of these changes. If you are interested in using NuPIC in a product, the code may be suitable as-is, or you may wish to make additional changes.

## Learning Resources

1. Read [Biological and Machine Intelligence](http://numenta.com/biological-and-machine-intelligence/).
1. Go to [HTM School](https://numenta.org/htm-school/)
1. Review the [API](https://numenta.github.io/nupic/)
3. Check out the [NuPIC Walkthrough](http://nbviewer.ipython.org/github/numenta/nupic/blob/master/examples/NuPIC%20Walkthrough.ipynb) ([source](http://github.com/numenta/nupic/blob/master/examples/NuPIC%20Walkthrough.ipynb))

### Visualization Tools

It is useful for understanding and debugging to visualize the state of the CLA at any point during a model's lifetime. There are a few tools for this:

- [HTM School THREE.JS animations](https://github.com/htm-community/htm-school-viz) (pretty complicated, see it in action on [HTM School](http://numenta.org/htm-school/))
- [Cerebro2](https://github.com/numenta/nupic.cerebro2) **[unmaintained]** ([see this video introduction from the 2014 Spring Hackathon](https://www.youtube.com/watch?v=8ITw_80NRys&list=UU8-ttzWLgXZOGuhUyrPlUuA))
- [NuPIC Studio](https://github.com/nupic-community/nupic.studio) **[unmaintained]** provides an intuitive HTM construction toolkit and 3D visualizations. Check out the [wiki for tutorials](https://github.com/nupic-community/nupic.studio/wiki).

### Videos

#### [CLA as Implemented in NuPIC](https://www.youtube.com/watch?v=H3lPxKhi1I0)

> We don't call it "CLA" anymore.

[![CLA as Implemented in NuPIC](http://img.youtube.com/vi/H3lPxKhi1I0/hqdefault.jpg)](http://www.youtube.com/watch?v=H3lPxKhi1I0)

Numenta engineer Chetan Surpur goes into great detail about the implementations of the spatial and temporal poolers in NuPIC.

- [Slides](http://chetansurpur.com/slides/2014/5/4/cla-in-nupic.html#1)

#### [Random Distributed Scalar Encoder](https://www.youtube.com/watch?v=_q5W2Ov6C9E)

[![Random Distributed Scalar Encoder](http://img.youtube.com/vi/_q5W2Ov6C9E/hqdefault.jpg)](http://www.youtube.com/watch?v=H3lPxKhi1I0)

Chetan Surpur describes the new Random Distributed Scalar Encoder in NuPIC.

#### [Getting Predictions out of HTM (CLA Classifier)](https://www.youtube.com/watch?v=QZBtaP_gcn0)

[![Getting Predictions out of HTM (CLA Classifier)](http://img.youtube.com/vi/QZBtaP_gcn0/hqdefault.jpg)](http://www.youtube.com/watch?v=QZBtaP_gcn0)

#### [The NuPIC Network API](https://www.youtube.com/watch?v=g9yS9zFt3dM)

[![The NuPIC Network API](http://img.youtube.com/vi/g9yS9zFt3dM/hqdefault.jpg)](http://www.youtube.com/watch?v=g9yS9zFt3dM)

## Pages About NuPIC Implementation

- [Intro to the Algorithms](Introduction-to-the-Algorithms)
- [NuPIC Architecture](NuPIC-Architecture)
- [Spatial Pooler](Spatial-Pooler)
- [Temporal Pooler](Temporal-Pooler)
- [Online Prediction Framework](Online-Prediction-Framework)
  - [OPF-Code-Review-(29-Aug-2011)](OPF-Code-Review-(29-Aug-2011))
- [NuPIC API: A Bird's Eye View](NuPIC-API---A-bird's-eye-view)
- [NuPIC Core Network API](nupic-core-network-api)
- [Anomaly Detection](Anomaly-Detection-and-Anomaly-Scores)
- [CLA Classifier](CLA-Classifier)
- [CLA for Machine Learning / Artificial Intelligence Researchers](CLA-for-ML-AI-Researchers)
- [Classifier Algorithms](Classifier-algorithms)
- [Classifiers](Classifiers)
- [Comparing NuPIC to other ML techniques](Comparing-NuPIC-to-other-ML-techniques)
- [Models](Models)
- [Spatial Classification](Spatial-Classification)
- [Inference Types](inference-types)

<table>
<tr>
  <td>
    <a href="Using-NuPIC"><strong>Using NuPIC</strong></a>
  </td>
  <td>
    <a href="Using-NuPIC"><img src="images/icons/left-arrow.png"/></a>
  </td>
  <td>
    <a href="Home"><img src="images/icons/home.png"/></a>
  </td>
  <td>
    <a href="Creating-Applications"><img src="images/icons/right-arrow.png"/></a>
  </td>
  <td>
    <a href="Creating-Applications"><strong>Creating Applications</strong></a>
  </td>
</tr>
</table>
