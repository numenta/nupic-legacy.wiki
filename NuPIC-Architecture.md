##  Network Engine Architecture

## 1	Introduction

The Numenta Platform for Intelligent Computing (NuPIC) allows programmers to design, create, train, test and deploy Hierarchical Temporary Memory (HTM) technology. As described in the NuPIC 2 Overview document, NuPIC consists of a Network Engine library along with layered software including examples and frameworks. Core HTM functionality is provided by the Network Engine, which can create and manipulate HTM Networks. 

## 2	Goals and Technical Requirements

An HTM Network is a collection of Regions that implement HTM algorithms and other algorithms.  The Network Engine allows users to create and manipulate HTM Networks, including:
-	Creating, saving and loading networks
-	Configuring networks
-	Running networks
-	Querying networks

The design goals of the Network Engine were:

-	Provide all essential functionality for using HTM Networks, but no more.
Additional functionality provided by layered libraries. 
-	Excellent performance
The Network Engine should add negligible overhead
-	Easy to understand and use. 
The API should be consistent and easy to learn; it should not use fancy or obscure language features.
-	Clean architecture and transparent behavior
A "Network" is a Network, not a proxy; no asynchronous operation; exceptions propagate directly to the caller and the call stack is visible and comprehensible. 
-	Easy to add support for new algorithms
Modular architecture for algorithms; isolate algorithm developers from needing to know much about Network Engine internals. 

## 3	Overview of the Network Engine

### 3.1	Network Structure

An example  HTM network is shown in Figure 1.

[Needs to place example htm network here]

The key structural features of this network are:
-	A network is composed of zero or more named regions
-	A region has zero or more named inputs and zero or more named outputs
-	The output of one region may be connected to the input of another region with a link. 
While the figure does not show it, an input may be linked to multiple outputs and vice-versa. 

### 3.2	Object Model

The Network Engine is a library written in C++ using an object-oriented design. 

The Network Engine defines a class corresponding to each of the components shown in Figure 1. Each of which is discussed in more detail in the next section. They are:
-	Network
-	Region
-	Input
-	Output
-	Link

Additionally, the RegionImpl class provides a base class for different region types (which of which can implement a separate algorithm) and the LinkPolicy class provides a base class for different link behaviors. 

A few other auxiliary classes are present in the API, including the NodeSpec, Collections and Dimensions.

Note: as of 10/2010, a Region is logically a collection of one or more nodes, and there is a corresponding node class. It is possible that we will remove nodes from the object model. Because of this, nodes and region functionality related to nodes are not described in this document. 


