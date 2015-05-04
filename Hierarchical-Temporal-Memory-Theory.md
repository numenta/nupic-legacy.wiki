# Hierarchical Temporal Memory

## About HTM Theory

There are many things humans find easy to do that computers are currently unable to do. Tasks such as visual pattern recognition, understanding spoken language, recognizing and manipulating objects by touch, and navigating in a complex world are easy for humans. Yet despite decades of research, we have few viable algorithms for achieving human-like performance on a computer.

In humans, these capabilities are largely performed by the neocortex. Hierarchal Temporal Memory (HTM) is a technology modeled on how the neocortex performs these functions. It offers the groundwork for building machines that approach or exceed human level performance for many cognitive tasks. HTM is implemented within the [NuPIC](http://numenta.org) open source project. NuPIC can run anywhere, including on embedded systems and distributed sensors.

Here are some great resources for learning more about Hierarchical Temporal Memory (HTM), sparse distributed representations, spatial pooling, and temporal sequence memory:

* [Numenta's Learning Center](http://numenta.com/learn/) (located at numenta.com)
* [On Intelligence](http://www.amazon.com/Intelligence-Jeff-Hawkins/dp/0805078533/ref=sr_1_1) book
* [HTM White Paper](http://numenta.com/learn/hierarchical-temporal-memory-white-paper.html)

**Note:** You may notice old references in our documents to the "Cortical Learning Algorithm", or "CLA". These are simply older terms used to describe our Hierarchical Temporal Memory (HTM) technology, which we no longer use.

## Online Learning

Most machine learning techniques are relatively static.  A model is constructed
from a training data set, verified on a testing data set, and then applied to
real-world data. However the patterns and structure in the world changes over
time. Therefore previously accurate models must be regularly retrained with new
data, repeating the time and expense of the original process.

HTM on the other hand is an online learning system.  It does not require
conventional training and testing data sets. Instead, HTM learns continuously
with each new data point.  HTM is constantly making predictions which are
continually verified as more data arrives.  As the underlying patterns in the
data change HTM adjusts accordingly.  An online learning system such as HTM
forces you to think about many things differently than you do with algorithms
that rely on static training data sets.

### The NuPIC-Theory Mailing List

We have several mailing list for the NuPIC community, one of which is dedicated entirely to the theory behind NuPIC. If you have questions about the theory, or just want to lurk and read others discuss it, you can sign up for the [nupic-theory mailing list here](http://lists.numenta.org/mailman/listinfo/nupic-theory_lists.numenta.org). Jeff Hawkins is a regular poster on this list, so you can ask him questions about his ideas and he might answer as he has the time.

### Videos

#### [CLA Basics Video](http://www.youtube.com/watch?v=z6r3ekreRzY)

[![CLA Basics Video](http://img.youtube.com/vi/z6r3ekreRzY/hqdefault.jpg)](http://www.youtube.com/watch?v=z6r3ekreRzY)

Rahul Agarwal, a former-Numenta engineer, gave a great introduction to some of the basics behind the CLA and its implementation within NuPIC. This is a great primer for anyone interested in learning more about how the neocortex works, as well as how it is implemented in NuPIC. 

#### [CLA Deep Dive](http://www.youtube.com/watch?v=QBs-2_wl_JM)

[![CLA Deep Dive](http://img.youtube.com/vi/QBs-2_wl_JM/hqdefault.jpg)](http://www.youtube.com/watch?v=QBs-2_wl_JM)

Subutai Ahmad, Numenta VP of Engineering, detailed some aspects of the CLA at our [2013 Fall Hackathon](http://numenta.org/blog/2013/11/06/2013-fall-hackathon-outcome.html). He discussed an interesting property of SDR's affecting temporal pooling and hierarchies. The interactive session included a lot of Q&A. [Slides](http://numenta.org/resources/hackathon/2013-10/November_2013_hackathon_subutai.pdf).

#### [CLA as Implemented in NuPIC](https://github.com/numenta/nupic/wiki/Learning-NuPIC#cla-as-implemented-in-nupic)

[![CLA Deep Dive](http://img.youtube.com/vi/H3lPxKhi1I0/hqdefault.jpg)](https://www.youtube.com/watch?v=H3lPxKhi1I0)

Numenta engineer Chetan Surpur goes into great detail about the implementations of the spatial pooler and temporal memory in NuPIC.

#### [Sensory-motor Integration in HTM Theory](http://www.youtube.com/watch?v=ZFazR5yqesk)

![Sensory-motor Integration in HTM Theory](http://img.youtube.com/vi/ZFazR5yqesk/hqdefault.jpg)

The neocortex generates most of our high level behavior and every region in the neocortex has some form of motor output.  In this talk Jeff Hawkins will describe what we know about how the cortex generates behavior and how behavior fits within the framework of Hierarchical Temporal Memory theory.  Although we don't yet have a comprehensive theory of how the neocortex generates behavior we do understand several of the major components giving us hope that a comprehensive theory may be reachable in the near future.

### Quizzes

- [Sparse Distributed Representations Quiz](Sparse-Distributed-Representations-Quiz)
- [Spatial Pooling Quiz](Spatial-Pooling-Quiz)
- [Temporal Memory Quiz](Temporal-Memory-Quiz)

### Wiki Pages About Theory

- [Reading List](Reading-List)
- [Cortical Learning Algorithm](Cortical-Learning-Algorithm)
  - [Encoders](Encoders)
  - [Spatial Pooler](Spatial-Pooler)
  - [Temporal Memory](Temporal-Memory)
  - [CLA Classifier](CLA-Classifier)
- [Sparse Distributed Representations](Sparse-Distributed-Representations)
- [Hierarchical Temporal Memory](Hierarchical-Temporal-Memory)
- [Jeff's New Ideas About Temporal Pooling](New-Ideas-About-Temporal-Pooling)
- [Sensorimotor Integration](Sensorimotor-Integration)
- [CLA for ML and AI Researchers](CLA-for-ML-AI-Researchers)
  - [Working Google Doc](https://docs.google.com/document/d/1wnd-V03uaBoUe7RkGH2k5sYHUl1jAoEtKTVTY_Fjr8I/edit)
- [Community-Provided Content about CLA/HTM](http://numenta.org/community-content.html)


<table>
<tr>
  <td>
    <a href="Home"><img src="images/icons/home.png"/></a>
  </td>
  <td>
    <a href="Installing-and-Building-NuPIC"><img src="images/icons/right-arrow.png"/></a>
  </td>
  <td>
    <a href="Installing-and-Building-NuPIC"><strong>Installing and Building NuPIC</strong></a>
  </td>
</tr>
</table>