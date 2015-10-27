## Contents
- [Introduction](#introduction)
  - [Requirements](#requirements)
- [Data](#data)
  - [Getting Data](#getting-data)
    - [River View](#river-view)
    - [Other Public Data Sets](#other-public-data-sets)
    - [Portable Device Sensors](#portable-device-sensors)
- [NuPIC APIs](#nupic-apis)
  - [The Online Prediction Framework (OPF)](#the-online-prediction-framework-opf)
  - [The Network API](#the-network-api)
- [Tools](#tools)
  - [HTM Engine](#htm-engine)
  - [Fluent](#fluent)
  - [Cortical.IO](#corticalio)
- [Example Apps](#example-apps)
  - [Reference Apps](#reference-apps)
    - [Taurus](#taurus) (Grok for Stocks)
    - [HTM for IT](#htm-for-it)
    - [Rogue Behavior](#rogue-behavior)
    - [Audio Signal Analysis](#audio-signal-analysis)
    - [Skeleton HTMEngine APP](#skeleton-htmengine-app)
  - [Tutorial Apps](#tutorial-apps)
    - [Hot Gym](#hot-gym)
    - [HTM Engine Traffic Anomalies](#htm-engine-traffic-anomalies)
    - [Geospatial Tracking](#geospatial-tracking)
    - [Predicting a Sine Wave](#predicting-a-sine-wave)
- [Ideas](#ideas)
  - [Biometric](#biometric)
  - [Geospatial](#geospatial)
  - [Earth Science](#earth-science)
  - [Human Behavior](#human-behavior)
- [Advanced](#advanced)
  - [Swarming](#swarming)

* * *
[☝︎ Table of Contents](#contents)

## Introduction

So, you want to build an application with NuPIC? This page provides practical guidance and advice for the budding NuPIC application developer. 

### Requirements

This reference is meant to support NuPIC application development, so you will need to have [NuPIC](https://github.com/numenta/nupic) installed. For some sections below, you should have some Python experience. However, if you don't have Python experience, you can do a lot by use the [HTM Engine](#htm-engine), which allows you to create your own NuPIC client application in any programming environment you like. 

For some apps, you may need to run a [Swarm](#swarming), which requires that you have MySQL installed and running. In general, individual tools listed below may have additional requirements, so be sure to check their README pages for installation instructions.

* * *
[☝︎ Table of Contents](#contents)

## Data

The nature of the brain and HTM dictate the best form of data for NuPIC: _**streaming temporal data**_. HTM works best with data having a strong temporal component that changes continuously. Some examples:

- [a path of coordinates an object takes over time](https://www.movebank.org/)
- [a sensor reading of water temperature taken every hour on a beach](http://data.numenta.org/chicago-beach-water-quality/Calumet%20Beach/data.html?limit=500)
- [stock volume](http://data.numenta.org/yahoo-finance-prices/MSFT/data.html?limit=500)
- [energy consumption of a building or appliance over time](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/prediction/one_gym)
- machine temperature readings over time

Note that every example above has changing values of data over time. The patterns in this data are temporal patterns. For example, the energy consumption of a building will have obvious daily and weekly patterns, depending on the purpose of the building. These patterns can be learned by NuPIC models and acted upon given NuPIC's predictions of future data and anomaly indications.

### Getting Data

It can be difficult to find high quality streaming temporal data in a format that is easy to consume. The NuPIC community has been collecting possible data sources for a long time. Below are some resources we've put together to help provide data for NuPIC applications. 

#### River View

[![River View](http://data.numenta.org/static/images/river-view.jpg)](http://data.numenta.org/)

[**River View**](http://data.numenta.org/) collects publicly accessible temporal data streams over time and caches them in an easy-to-query interface. Many public data streams only expose real-time data, neglecting to allow the querying of historical data. River View caches data from the source, making near-real-time data available as well as up to 3 months of historical data. The [data.numenta.org](http://data.numenta.org/) River View instance is currently caching nearly 7,000 data streams, including:

- Chicago beaches [weather](http://data.numenta.org/chicago-beach-weather/63rd%20Street%20Weather%20Station/data.html?limit=500) and [water quality](http://data.numenta.org/chicago-beach-water-quality/63rd%20Street%20Beach/data.html?limit=500) data
- [New York City traffic](http://data.numenta.org/nyc-traffic/keys.html)
- [Minnesota traffic](http://data.numenta.org/mn-traffic-sensors/T4013/data.html?limit=500) (this is just a sample, there are over 6,000 other traffic sensor data streams)
- [stock prices](http://data.numenta.org/yahoo-finance-prices/AAPL/data.html?limit=500) and [other stock metrics](http://data.numenta.org/yahoo-finance-stats/AAPL/data.html?limit=500)
- [global earthquake activity](http://data.numenta.org/usgs-earthquakes/usgs-earthquakes/data.html?limit=500) from USGS
- [crimes in San Francisco, CA](http://data.numenta.org/sfpd-incidents/sfpd-incidents/data.html?limit=500)
- [911 calls in Portland, OR](http://data.numenta.org/portland-911/portland-911/data.html?limit=500)
- [energy demand](http://data.numenta.org/ercot-demand/system_wide_demand/data.html?limit=500) and [load](http://data.numenta.org/ercot-loads/actual_loads_of_weather_zones/data.html?limit=500) for the state of Texas

These are just some examples of existing "Rivers" available for anyone to consume. Anyone can add a new River to River View by following [these instructions](https://github.com/nupic-community/river-view/wiki/Creating-a-River). As soon as the new river is merged into the codebase and redeployed to <http://data.numenta.org>, the River will start collecting data. Give it a few weeks and see what kinds of temporal patterns you can uncover!

If you think you might need to set up a River to collect data for your NuPIC application, don't delay! We are accepting pull requests at <https://github.com/nupic-community/river-view>. The sooner you get your River started, the more accumulated data you'll have to use. 

#### Other Public Data Sets

There are a lot of potential public data sources that have not been exploited. We've been keeping a list of them at [Data Sets for NuPIC](Data-Sets-for-NuPIC).

#### Portable Device Sensors

There are a plethora of hackable sensor devices today with APIs for getting streams of live data. Here are a few examples:

- [SmartThings](https://www.smartthings.com/developers/)
- [Muse](http://www.choosemuse.com/developer-kit/)
- [OpenBCI](http://www.openbci.com/)
- [Spark](https://www.sparkfun.com/)

Spark also offers a data service much like [River View](#river-view) that allows Spark device users to upload their own data sets for anyone to use: <https://data.sparkfun.com/streams/>

* * *
[☝︎ Table of Contents](#contents)

## NuPIC APIs

NuPIC exposes two primary interfaces: the [Network API](#the-network-api) and the [Online Prediction Framework](#the-online-prediction-framework-opf) (OPF). The OPF is an easier-to-use interface, but compromises the flexibility to create new network structures. The Network API is a lower-level API designed to allow users the power and flexibility to construct hierarchical structures of nodes. 

The OPF takes a typical network design and wraps it in a model class so it can be easily created. Many of our examples use the OPF because it is easier to set up new experiments. 

There is also a third API for [Swarming](#swarming), which allows users to find the best model parameters for a particular data set using a particle swarm optimization algorithm. This API is not always needed, however, so it is listed in the [Advanced](#advanced) section.

### The Online Prediction Framework (OPF)

The OPF is a Python-only convenience library that uses the [Network API](#network-api). The primary classes it exposes to users are the [`Model`](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1model_1_1_model.html) and the [`ModelFactory`](http://numenta.org/docs/nupic/classnupic_1_1frameworks_1_1opf_1_1modelfactory_1_1_model_factory.html).

> Online Prediction Framework (OPF) is a framework for working with and deriving predictions from online learning algorithms, including HTM. OPF is designed to work in conjunction with a larger architecture, as well as in a standalone mode (i.e. directly from the command line). It is also designed such that new model algorithms and functionalities can be added with minimal code changes.

More complete documentation on the OPF can be found on the [Online Prediction Framework](Online-Prediction-Framework) wiki page. Here are some examples of applications using the OPF interface:

- [`examples/opf/clients/cpu`](https://github.com/numenta/nupic/tree/master/examples/opf/clients/cpu)
- [`examples/opf/clients/hotgym/prediction/one_gym`](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/prediction/one_gym)
- [`examples/opf/clients/hotgym/anomaly`](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/anomaly)
- [`examples/opf/clients/hotgym/anomaly/one_gym`](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/anomaly/one_gym)

### The Network API

[![Thumbnail of Network API video](http://img.youtube.com/vi/S-0thrzOHTc/hqdefault.jpg)](https://www.youtube.com/watch?v=S-0thrzOHTc)

The Network API interface is defined in C++, but also exported in a Python interface. So it can be used from either C++ or Python. 

> An HTM Network is a collection of Regions that implement HTM algorithms and other algorithms. The Network Engine allows users to create and manipulate HTM Networks

See the [Network API](Network-API) wiki page for a complete description. Examples of Network API usages can be found at [`examples/network`](https://github.com/numenta/nupic/tree/master/examples/network).

* * *
[☝︎ Table of Contents](#contents)

## Tools

These tools exist outside of the core NuPIC codebase. They are not HTM implementations, but they can help users to create HTM applications.

### HTM Engine

> [HTM Engine](https://github.com/numenta/numenta-apps/tree/master/htmengine) is a framework used for creating and running hundreds of NuPIC anomaly detection models simultaneously. It manages memory and CPU usage by serializing models to disk when they are inactive. This means models only utilize system resources when they are learning new data and returning anomaly indications.

First, some disclaimers. HTM Engine:
- only runs anomaly detection models
- does not generate predictions, only anomaly scores and likelihoods
- provides a model interface that can only monitor one field of data per model

That said, HTM Engine is a very useful tool for anomaly detection problems when hundreds of potential scalar metrics are involved because it allows you to easily stand up a server that handles scaling models automatically.

See the [README](https://github.com/numenta/numenta-apps/tree/master/htmengine) for complete installation instructions, including a tutorial screencast ([mentioned below](#htm-engine-traffic-tutorial)).

### Cortical.IO

[Cortical.IO](http://www.cortical.io/) is a partner of Numenta. Their basic API provides SDRs (called _fingerprints_) for words, sentences, and paragraphs. They have additional services for more advanced processing. The [demos on their website](http://www.cortical.io/demos.html) are comprehensive.  You can sign up for a [free API key](http://www.cortical.io/resources_apikey.html) for experimentation. 

There are two Python clients for the Cortical.IO API:
- [Official Cortical.IO Python Client](https://github.com/cortical-io/python-client-sdk)
- [cortipy](https://github.com/numenta/cortipy) (Numenta's client)

The SDRs returned from Cortical.IO's APIs can be used directly by NuPIC if passed into the temporal memory module or temporal pooler. You can see an example of this in the [Fluent](#fluent) library.

### Fluent

Fluent is a platform for building language / NLP-based applications using NuPIC and Cortical.io's API. This project is currently in research-mode, so it is not stable enough to promote to NuPIC application developers yet. We have future plans to release a version of Fluent that does not depend on `nupic.research`. 

Details coming soon...

* * *
[☝︎ Table of Contents](#contents)

## Example Apps

The NuPIC community keeps several experiments and example applications on the [NuPIC Community GitHub Organization](https://github.com/nupic-community). Anyone interested in sharing their example application is welcome to chat with us on the [nupic-discuss](http://numenta.org/lists/) mailing list or our [Gitter chat room](https://gitter.im/numenta/public?utm_source=share-link&utm_medium=link&utm_campaign=share-link).

### Reference Apps

These are sample applications that don't include detailed tutorials. They are more for reference. You might want to use them as examples for how to do certain things with NuPIC. 

#### Taurus

"Taurus" is the development code word for _[Grok for Stocks](http://numenta.com/grok-for-stocks/)_. 

> Grok for Stocks is an example HTM application that continually monitors hundreds of publicly traded companies and alerts you if something unusual is happening to any of them. Grok for Stocks uses HTM machine intelligence algorithms to model stock price, stock volume, and Twitter data related to 200 of the largest publicly traded companies. Companies monitored include Apple, Google, Amazon, and Starbucks. Grok for Stocks is a mobile application that runs on Android-based phones.

This complete application is available for free download on the [Google Play Store](https://play.google.com/store/apps/details?id=com.numenta.taurus) for Android devices.

The complete source code for Grok for Stocks includes several components:

##### [taurus](https://github.com/numenta/numenta-apps/tree/master/taurus)

A server application that implements HTM Engine for the purpose of collecting and reporting on company metrics. Custom metrics are used for Stock Price, Stock Volume, and Twitter handle tweet volume. A RESTful API is provided to support the Taurus Mobile application.

##### [taurus.monitoring](https://github.com/numenta/numenta-apps/tree/master/taurus.monitoring)

Implements several monitors of the Taurus infrastructure and a supporting database.

##### [taurus.metric_collectors](https://github.com/numenta/numenta-apps/tree/master/taurus.metric_collectors)

Implements metric collection agents for twitter and xignite data sources which forward data to a running Taurus instance.

##### [taurus-mobile](https://github.com/numenta/numenta-apps/tree/master/taurus-mobile)

Application-specific Android source code for the mobile app.

##### [mobile-core](https://github.com/numenta/numenta-apps/tree/master/mobile-core)

The Mobile App is composed of reusable components that are used by all Numenta mobile client applications.

#### HTM for IT

"Grok" is the development codeword for [HTM for IT](http://numenta.com/grok/). 

The complete source code for _HTM for IT_ includes several components:

##### [grok](https://github.com/numenta/numenta-apps/tree/master/grok)

Grok is an application for monitoring IT infrastructure and notifying on anomalous behavior. This is the server running HTM Engine.

##### [grok-cli](https://github.com/numenta/numenta-apps/tree/master/grok-cli)

This repository contains the Grok Command line interface (CLI). grokcli allows you to easily interact with a Grok server through the command line including creating instances, etc.

##### [grok-mobile](https://github.com/numenta/numenta-apps/tree/master/grok-mobile)

Application-specific Android source code for the mobile app.

##### [mobile-core](https://github.com/numenta/numenta-apps/tree/master/mobile-core)

The Mobile App is composed of reusable components that are used by all Numenta mobile client applications.

#### [Rogue Behavior](https://github.com/numenta/nupic.rogue)

> Metrics collection agent for the Numenta Rogue showcase application and consists of two primary components: A long-running metric collection agent, which periodically polls various metrics and records the results to a local database, and a separate process for forwarding metrics to a Grok server for analysis.

#### Audio Signal Analysis

A couple of projects may be of interest in this area:
- [nupic.critic](https://github.com/nupic-community/nupic.critic)
- [nupic.audio](https://github.com/nupic-community/nupic.audio)

#### Skeleton HTMEngine App

- [skeleton-htmengine-app](https://github.com/nupic-community/skeleton-htmengine-app)

* * *
[☝︎ Table of Contents](#contents)

### Tutorial Apps

#### Hot Gym

The ["hot gym"](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym) sample application has been around for a long time, and was one of the first real-world applications of NuPIC that proved the value of cortically-inspired learning algorithms. The data used is real energy consumption data from a gym in Australia, which simply contains a timestamp and float value for energy consumption.

This collection of tutorials uses the "Hot Gym" premise to illustrate many ways users can set up and run a NuPIC application against real-world data.

- [Basic Anomaly Client through OPF](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/anomaly)
- [Prediction with OPF](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/prediction/one_gym)
- [Anomaly Detection with OPF](https://github.com/numenta/nupic/tree/master/examples/opf/clients/hotgym/anomaly/one_gym)

#### HTM Engine Traffic Anomalies

[![YouTube Screenshot of HTM Engine Tutorial](http://img.youtube.com/vi/lzJd_a6y6-E/hqdefault.jpg)](https://github.com/nupic-community/htmengine-traffic-tutorial)

This tutorial application comes complete with an instructional video, fully commented example codebase, and a runtime that pulls live data from River View.

#### Geospatial Tracking

Shows examples of geospatial anomaly detection using canned and manually recorded GPS paths.

[![NuPIC Geospatial Tracking Application Tutorial](http://img.youtube.com/vi/M4dD9wCQLkA/hqdefault.jpg)](https://github.com/numenta/nupic.geospatial)

#### Predicting a Sine Wave

[![Predicting Sine Waves with NuPIC](http://img.youtube.com/vi/KuFfm3ncEwI/hqdefault.jpg)](https://github.com/rhyolight/nupic.examples/tree/master/sine-prediction)

Not the most practical example, but an example nonetheless. 

* * *
[☝︎ Table of Contents](#contents)

## Ideas

Looking for inspiration? Check out these videos of demos from our previous hackathons:

- [2014 Spring NuPIC Hackathon Demos](https://www.youtube.com/playlist?list=PL3yXMgtrZmDpMeCpPoJf7iMO2lHTTSvd-)
- [2014 Fall NuPIC Hackathon](https://www.youtube.com/playlist?list=PL3yXMgtrZmDo4uTtO8Fqialyf6O1szHaT)
- [2015 Spring NuPIC Hackathon](https://www.youtube.com/playlist?list=PL3yXMgtrZmDpDhDZvixTUubv9R9cpZK4T)

Additionally, here are some topical suggestions for projects:

### Biometric

- Look for anomalies in human heartbeats. You can get this data from [sound recordings](http://www.med.umich.edu/lrc/psb_open/repo/primer_heartsound/primer_heartsound.html) (there are more online if you poke around), electrocardiograms (EKG), or other heart monitoring devices. Try it identify the onset of an irregular heartbeat. 
- Electroencephalogram (EEG) data from devices like [OpenBCI](http://www.openbci.com/) or [Muse](http://www.choosemuse.com/).
- Collect accelerometer data from human movements. Attempt to classify the movements.

### Geospatial

- Attach a location-tracking device to a pet. See if you can correlate high anomaly indications with abnormal behaviors.
- Attach a GPS device to your car to identify anomalies in your routine.
- Track satellites through space and identify anomalies in their movements.

### Earth Science

- Identify weather anomalies in one or more of several weather feeds in [River View](#river-view):
  - [Chicago beach water quality](http://data.numenta.org/chicago-beach-water-quality/meta.html)
  - [Chicago beach weather](http://data.numenta.org/chicago-beach-weather/meta.html)
  - [Missouri flood levels](http://data.numenta.org/mo-water-levels/meta.html)
  - [Air quality from US cities](http://data.numenta.org/airnow/meta.html)
  - [Worldwide earthquake data from USGS](http://data.numenta.org/usgs-earthquakes/meta.html)

### Human Behavior

- Try to identify traffic accidents before the news media or DOT reports them:
  - [NYC traffic](http://data.numenta.org/nyc-traffic/meta.html)
  - [Twin Cities metro area traffic](http://data.numenta.org/mn-traffic-sensors/meta.html) (high quality data feed!)
  - [Houston TX freeway traffic](http://data.numenta.org/houston-freeway-traffic/meta.html)
- Find patterns in 911 calls
  - [Portland OR 911 calls](http://data.numenta.org/portland-911/meta.html)
- Find patterns in crime reports
  - [San Francisco CA crime incident reports](http://data.numenta.org/sfpd-incidents/meta.html)
- Find patterns in stock prices or volumes
  - [Yahoo! stock data](http://data.numenta.org/yahoo-finance-prices/meta.html)

* * *
[☝︎ Table of Contents](#contents)

## Advanced

### Swarming

> Swarming is a process that automatically determines the best model for a given dataset. By "best", we mean the model that most accurately produces the desired output. Swarming figures out which optional components should go into a model (encoders, spatial pooler, temporal pooler, classifier, etc.), as well as the best parameter values to use for each component.

[![Swarming in NuPIC](http://img.youtube.com/vi/xYPKjKQ4YZ0/hqdefault.jpg)](http://www.youtube.com/watch?v=xYPKjKQ4YZ0)

- [Running Swarms](Running-Swarms)
- [Swarming Algorithm](Swarming-Algorithm)


* * *
[☝︎ Table of Contents](#contents)


* * *

<table>
<tr>
  <td>
    <a href="Learning-NuPIC"><strong>Learning NuPIC</strong></a>
  </td>
  <td>
    <a href="Learning-NuPIC"><img src="images/icons/left-arrow.png"/></a>
  </td>
  <td>
    <a href="Home"><img src="images/icons/home.png"/></a>
  </td>
  <td>
    <a href="Contributing-to-NuPIC"><img src="images/icons/right-arrow.png"/></a>
  </td>
  <td>
    <a href="Contributing-to-NuPIC"><strong>Contributing to NuPIC</strong></a>
  </td>

</tr>
</table>