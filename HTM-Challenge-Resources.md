
![Numenta HTM Challenge image](images/htm-challenge-square.png)

> This page supports participants of the [HTM Challenge](http://htmchallenge.devpost.com), which is an online HTM application contest. See <http://htmchallenge.devpost.com> for details about how you can submit a project. If you are not participating, but are interested in attending the on-site event that concludes the online contest, you can RSVP for the [HTM Challenge Meetup](http://www.meetup.com/numenta/events/224711586/). 

* * *

## Contents

- [Events](#events)
- [New to HTM?](#new-to-htm)
  - [What is Hierarchical Temporal Memory?](#what-is-hierarchical-temporal-memory)
  - [Quick Start Guide](#quick-start-guide)
    - [Step 1: See What You Can Do](#Step-1:-See-What-You-Can-Do)
    - [Step 2: Try some code](#Step-2:-Try-some-code)
    - [Step 3: Install Nupic and Try the Hot Gym example yourself](#Step-3:-Install-Nupic-and-Try-the-Hot-Gym-example-yourself)
    - [Step 4: You are good to go](#Step-4:-You-are-good-to-go)
  - [HTM Implementations](#htm-implementations)
    - [NuPIC](#nupic)
      - [NuPIC Example Applications](#nupic-example-applications)
    - [HTM.Java](#htmjava)
      - [HTM.Java Example Applications](#htmjava-example-applications)
    - [Comportex](#comportex)
      - [Comportex / ComportexViz Example Applications](#comportex--comportexviz-example-applications)
- [Challenge Communication](#challenge-communication)
- [Application Ideas](#application-ideas)
- [Where's the Data?](#wheres-the-data)

* * *

## Events

There are two physical events associated with the HTM Challenge:
- [HTM Challenge Community Meetup](http://www.meetup.com/numenta/events/224711563/)
- [Numenta HTM Challenge Onsite](http://www.meetup.com/numenta/events/224711586/)

The HTM Challenge is being managed through DevPost at (create your submission here):
- http://htmchallenge.devpost.com/

## New to HTM?

_**Welcome to the NuPIC Wiki, HTM Challenge participants!**_ If you are new to HTM, this is the right place to learn more. One way to get started is to read through this Wiki, starting from the [Home](Home) page. While this wiki is primarily about one HTM implementation ([NuPIC](https://github.com/numenta/nupic)), there is a lot of info on HTM theory that is useful no matter what implementation you choose.

### What is Hierarchical Temporal Memory?

If you are totally new to HTM, our **[Learning Center](http://numenta.com/learn/)** is a great place to start. Have a look at the resources there before moving ahead. Then you can head over to our [Hierarchical-Temporal-Memory-Theory](HTM Theory) page to watch some more videos and read about details of ongoing research. 


## Quick Start Guide
If you are very new to Nupic, this section will help you get an idea of how to use Nupic, 
### Step 1: See What You Can Do
First lets see a video . In this video Matt, explains how to use Nupic to predict power consumption in a gym. The Training data contains actual consumption information over a period of time.  Once you are done seeing this video for the first time. 
[![Thumbnail of One Hot Gym Tutorial video](http://img.youtube.com/vi/S-0thrzOHTc/hqdefault.jpg)](https://www.youtube.com/watch?v=S-0thrzOHTc)


### Step 2: Try some code
This Ipython notebook has step by step walkthrough of some of the building blocks of
the nupic code. Lets try this . [ipython notebook](http://nbviewer.ipython.org/github/numenta/nupic/blob/master/examples/NuPIC%20Walkthrough.ipynb)

### Step 3: Install Nupic and Try the Hot Gym example yourself
Lets install Nupic, [Follow this link to install nupic](https://github.com/numenta/nupic)

Let try the One Hot Gym Example
[![Thumbnail of One Hot Gym Tutorial video](http://img.youtube.com/vi/S-0thrzOHTc/hqdefault.jpg)](https://www.youtube.com/watch?v=S-0thrzOHTc)

### Step 4: You are good to go
Now that you have see an example, tried some code and tried some data yourself, you are a can repeat the same with other sets of data . You should feel confident to participate in the Nupic Challenge now . Are we ready?

### HTM Implementations

You may use any HTM implementation to build your HTM Challenge application. The following are the most prominent and widely-used implementations.

#### [NuPIC](https://github.com/numenta/nupic)

**Python / C++**

If you have chosen the Numenta Platform for Intelligent Computing to build your HTM Challenge application, you might want to start at the beginning. Give our [main wiki page a good read](Home). After installing and looking through some tutorials, you should end up on the [Creating Applications](Creating-Applications) wiki page. 

##### NuPIC Example Applications

For NuPIC, we have a [list of applications](http://numenta.com/#applications), including:
- [Grok for IT](http://numenta.com/grok/) ([source code](https://github.com/numenta/numenta-apps/tree/master/grok))
- [Grok for Stocks](http://numenta.com/grok-for-stocks/) ([source code](https://github.com/numenta/numenta-apps/tree/master/taurus))
- [Rogue Behavior Detection](https://github.com/numenta/nupic.rogue)
- [Geospatial Anomaly Detection](https://github.com/numenta/nupic.geospatial)

NuPIC also has some community-created and maintained applications:
- [HTM Engine Traffic Anomalies](https://github.com/nupic-community/htmengine-traffic-tutorial)
- [NuPIC Studio](https://github.com/nupic-community/nupic.studio)
- [nupic.critic](https://github.com/nupic-community/nupic.critic)

#### [HTM.Java](https://github.com/numenta/htm.java)

**Java**

Official community-supported Java implementation of Hierarchal Temporal Memory (HTM), ported from the Numenta Platform for Intelligent Computing python project.

> The Java version of NuPIC provides a very straight forward implementation that contains all of the core features of NuPIC necessary to build an application. [There are demos](https://github.com/numenta/htm.java-examples/tree/master/src/main/java/org/numenta/nupic/examples/cortical_io) that illustrate how to work with the [Cortical.io API](http://cortical.io) as well, if you would like to use **HTM.java** and the **Cortical.io API** to build an NLP application.

> #### Easy Start
To start out, take a look at the [Network API (NAPI) Quick Start Guide](https://github.com/numenta/htm.java/wiki/NAPI-Quick-Start-Guide), which shows a few quick steps for getting a network of your choosing up and running. For more in depth guidance, see the [tests in the network package](https://github.com/numenta/htm.java/tree/master/src/test/java/org/numenta/nupic/network) for variations on usage.

> * To Download (Maven Central): [Go to Maven Central Search Page](http://search.maven.org/#search%7Cga%7C1%7Chtm.java) 
* To Include in Maven Project use:
```
<dependency>
  <groupId>org.numenta</groupId>
  <artifactId>htm.java</artifactId>
  <version>0.6.2</version>
</dependency>
```
* To download the source for the [latest release...](https://github.com/numenta/htm.java/releases)
* ...and support is readily available in our chat room: 
[![Gitter](https://img.shields.io/badge/gitter-join_chat-green.svg?style=flat)](https://gitter.im/numenta/htm.java?utm_source=badge)


##### HTM.Java Example Applications

- [HTM.Java Examples](https://github.com/numenta/htm.java-examples)

#### [Comportex](https://github.com/nupic-community/comportex)

**Clojure / ClojureScript**

Functionally composable cortex, an implementation of Hierarchical Temporal Memory as a Clojure library.

Comportex is not a port of NuPIC, it is a separate implementation based initially on the Numenta CLA white paper, and differs in many subtle ways from NuPIC. It was built primarily for understanding and developing HTM theory; as such a lot of effort was put into visualization, in the ComportexViz project.

In the spirit of Clojure, Comportex is more a library than a framework. The user controls simulations, and decides what to do with them. If you want to take the set of active cells and use them to generate predictions or anomaly scores, that is up to you. It's not going to do it for you.

If you take this path you should probably be comfortable with Clojure. We are happy to help, but won't be able to get you up to speed on Clojure itself.

-- Felix [@floybix](https://github.com/floybix) and Marcus [@mrcslws](https://github.com/mrcslws)

##### Comportex / ComportexViz Example Applications

- [Just look at amazing online demos that run in your browser](https://nupic-community.github.io/comportexviz/)
- Check out the [sweet Notebooky goodness](https://github.com/nupic-community/comportexviz)
  - Example: [Predicting power consumptions with HTM](http://mrcslws.com/gorilla/?path=hotgym.clj)

## Challenge Communication

During the submission period, Numenta personnel will be available to help on the following communication channels. 

- [DevPost Discussions](http://htmchallenge.devpost.com/forum_topics)

Please use the DevPost discussion forums for all communication about contest details, rules, judging, etc. We will be posting important information and updates there for participants, so please keep an eye on these forums.

- [Gitter](https://gitter.im/numenta/htm-challenge) (live chat, must have GitHub account)

For immediate technical assistance, this is the chatroom to join. If we cannot help you immediately here, please send your technical questions to the [nupic-discuss](http://numenta.org/lists/) mailing list (defined below).

- [NuPIC mailing lists](http://numenta.org/lists/)

Our mailing lists are our primary communication channels, particularly the [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org) list, which is where you should ask technical questions about getting your HTM application up and running. 

## Application Ideas

See [Creating Applications wiki section on "Ideas"](Creating-Applications#ideas).

## Where's the Data?

The best resources about possible HTM data sources exist [here on the Creating Applications wiki](https://github.com/numenta/nupic/wiki/Creating-Applications#data).