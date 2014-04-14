# Season of NuPIC 2014 Student Submissions

## 1. Simple AI for games using nupic

> Submitted by: Fernando Martinez (USA)

I am very interested in the [simple AI for games using NuPIC](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#2-simple-ai-for-games-using-nupic) being proposed by Kevin Martin Jose. If I remember correctly this is being based on a paper written by a group called DeepMind where they use their DeepQLearning algorithm to play six different Atari games with some success on some games. I am currently working on implementing their algorithm for the game Atari Asteroids in C++. I also have other training algorithms involving using a finite state machine to create neural network training data, this might be used as a form of weight initialization. I have high level insight on playing games competitively from when I used to play fighting games during my spare time. I know many methods used by humans which I think will be helpful to improving the DeepQLearning reinforcement learning algorithm.

## 2. Anomaly Detection of Electrocardiograms

> Submitted by: Pedro Tabacof (Brazil)

Based on [idea nº7 (Anomaly Detection Example Application)](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#7-anomaly-detection-example-application), I propose to apply NuPIC to detect anomalies of ECG (electrocardiogram) signals.

I could compare my results to this peer-reviewed article, which references a public dataset of regular and anomalous ECG signals: Chuah, Mooi Choo, and Fen Fu. "ECG anomaly detection via time series analysis." Frontiers of High Performance Computing and Networking ISPA 2007 Workshops. Springer Berlin Heidelberg, 2007. http://www.cse.lehigh.edu/~chuah/publications/wish07_anomaly.pdf

I could also evaluate whether this could be done in real-time for possible medical applications. If there is remaining time, I also would like to compare NuPIC to a different approach, such as Echo State Networks, which is a technology I intend to work with on my master thesis at the State University of Campinas (unfortunately there is little chance I could work with NuPIC on my masters degree).

## 3. Reconstruction for NuPIC

> Submitted by: Brendan Berman (United States)

I'm interested in [project 6 on the idea list](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#6-reintroduce-reconstruction-to-nupic) wiki page. 

My plan of action to tackle this project is to start by working though some of the examples, writing my own simple NuPIC based programs and reading through a significant portion of the source code in nupic.core, which will give me how the code is structured and worked with.  Ideally I will accomplish this by May 1.  Then I'll work with my mentors trying to gain a deep understanding of the theory behind reconstruction and how it was previously accomplished with the 'Classifier' code. After evaluating the 'Classifier' to see what does and does not work, I'll follow TDD principles to get a minimum viable product and then continue optimize the solution.

## 4. Spatial Pooler OCR

> Submitted by: Jim Bridgewater (USA)

I am interested in working on optical character recognition (OCR) in order to enable searching for words in scanned images of paper documents.  This could be accomplished by converting all document images to text files and searching with existing search tools, but a more interesting approach is to create an intelligent search tool that can find words in graphic images, many of which are not images of documents and cannot be converted to a text format in any meaningful way.

The repeatability of scanning a document with a bed scanner provides an excellent platform for testing the spatial pooler's sensitivity to similar inputs.  Two images of the same document can be almost identical when the document is not disturbed between scans and the same scanner settings are used.  Variations between images of the same document can be quantified when different scanner settings are used to produce those variations.  Image resolution, gamma, brightness and contrast can all be quantifiably controlled in a scanner front-end like XSane.  Real-world variation can also be introduced by removing and then replacing the document in the bed scanner between scans resulting in small changes in the placement and orientation of the document that would be difficult reproduce via software modification of the image data.

Scanning a document at different resolutions provides a means to test the spatial pooler's ability to store invariant forms.  Due to their resolution differences, these images will provide very different inputs to the spatial pooler even though the desired output is the same. I spent some time writing python code to parse JPEG images of documents into lines of text and then individual characters and the problem of how to identify a letter regardless of its size/resolution is a challenging problem that is in need of a good solution.

The spatial pooler's sensitivity to noise can be tested by modifying the image data to introduce noise. This could be as simple as changing pixel values by random amounts or it could get as elaborate as time allows for the development of image processing software that reproduces effects seen in real documents like non-uniform fading over time that resulted in a document with lighter print at the top and darker print at the bottom.

This project would also provide a means to test the capacity of the spatial pooler.  The tremendous number of fonts available today provides a nearly endless supply of characters for the training of an optical character recognition HTM.


## 5. Epilepsy Seizure prediction Using NuPIC

> Submitted by: Anubhav Chaturvedi (India)

[Please find the full proposal here](https://docs.google.com/document/d/1_sUWQWa-oJLZApOESP9eNMWsrtCust8h9meLB4R8MKY/edit?usp=sharing).

The sudden and seemingly unpredictable occurrence of seizures is the most compromising aspect of a disease like epilepsy. It affects life of numerous patients worldwide just because of the fear of seizure at a wrong place and time. Recent studies have indicated that there is a change in brain activity minutes or even hours before the actual seizure takes place. Such activity can be measured using continuous EEG recording. The algorithms so far have been unable to produce acceptable results. Because of the huge variety in EEG patterns of different patients, most of these algorithms generated some acceptable result when tweaked for individuals. There has also been a significant lack of statistical verification of existing techniques.

This projects proposes the use of NuPIC to read multichannel EEG input and predict the ictal event. NuPIC is primarily focussed on online learning and this problem seems to be a good fit for the platform. Advances in this project will not only provide great boost to the community but also help numerous epilepsy patients lead a much better life.

## 6. Benchmarking and Visualizing HTMs in JS on MNIST dataset by exploring hyper-parameter space 

> Submitted by: Curtis SerVaas (United States)

#### What

This is a combination of ideas [1](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#1-benchmark-nupic-cla-with-other-machine-learning-techniques-on-standard-datasets), [5](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#5-demonstrate-core-properties-of-the-spatialpooler), and [8](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#8-create-a-compelling-nupic-demo) in the SON idea list. 

[This is an implementation of Deep Neural Networks in JS](http://cs.stanford.edu/people/karpathy/convnetjs/demo/mnist.html) that allows the user to tune the hyper-parameters in real time, as well as see some of the properties of the DNN in real-time. 

[This is a draft of a paper on exploring the hyper-parameter space of neural-networks](https://github.com/mnielsen/nnlsv). 

I would like to create a JS implementation of the CLA algorithm that combines the ideas in the previous two links. 

It will visualize the SDRs of the network in real-time like in the [Cerebro demo](https://www.youtube.com/watch?v=WQWU1K5tE5o). So, we'll be able to answer questions like: 

1. "Trained vs an untrained SpatialPooler: how do the SDR’s differ?" 
1. "Impact of similar inputs: how does the output change as inputs have varying levels of similarity?" Also, how similar are the SDR's for similar inputs? 

In addition, it will explore and visualize hyper-parameter space by plotting accuracy of prediction as a function of number of columns, sparsity, and increment decrement ratios. 

While implementing these features, I will write lots of good documentation in workflowy. 
To see what this might look like, [here's my in-progress summary of "On Intelligence" in workflowy](https://workflowy.com/shared/f51215da-01ef-0aa7-5ad1-63290adbf5a1/). 

I think workflowy is a really awesome tool for groking things faster. I use it to take notes on pretty much everything I read. However, it has several limitations such as the fact that it is a tree rather than a general graph, and it doesn't have revision control ,which is why I'm currently working on creating an open source implementation that has those features (and more) (see below). 


#### Why? 

1. Greatly Increase the usability of the CLA algorithm. https://github.com/numenta/nupic/wiki/2014-Goals-For-NuPIC
1. Serve as a benchmark of the classification accuracy of the CLA algorithm on the MNIST dataset. I will survey the literature on benchmarking so as to follow best-practices: 
http://page.mi.fu-berlin.de/prechelt/NIPS_bench.html
1. Demonstrate the core properties of the spatial pooler. 
1. It will be a compelling Nupic demo. 

#### Experience
1. Have read On Intelligence and the CLA white-paper. 
1. Have implemented Decision trees as part of the CS 390 course at Purdue. 
https://www.cs.purdue.edu/homes/neville/courses/390DM/schedule.html
1. Have implemented PGMs for OCR as part of the Cousera PGM class. 
coursera.org/course/pgm
1. Founded an early-stage open source project: https://github.com/CurtisSV/ndentJS
1. App Academy graduate: appacademy.io

## 7. Research connection capabilities between CLAs and biological (wet) neural networks (and spiking ANNs)

> Submitted by: Felix Lanzalaco (scotland)

Hi, i am  Felix Lanzalaco, working towards a PhD in computational neuroscience at Open university UK.  My main focus is to find the bridge between AGi and brain simulation/emulation, and I have just co-authored a couple of publications due to be published shortly in special edition of Journal of Artificial General Intelligence edited by Randal Koene. These aim to dig out the brains core “information engine”.  [Preprint of one of these here](https://docs.google.com/file/d/0B_wcM5ZfmEE5MVZXM3lwUTdwMTg/edit). We reference Hawkins and Hinton several times.

Our approach is that we look at the brain in a multi-level view which includes the entire cortical and all limbic modules overall structure. For this reason our premise is these are all tightly integrated at the cortical/limbic level so if we focus on parts (including cortex as a part) we wont understand the engine fully as a system. The justification too lengthy to get into here, but is in the paper. Simply put the evolutionary study of structures finds we do not have a cortex which grew over a limbic system, rather they evolved cohesively together and scale together. This is a potential game changer, for cortically focused projects.

Our aim then meets back with numenta, to define the computing principles right back down to the underlying microcircuits. The bridging language to simplify this is to find the mathematical and physical approach for the study of the signals themselves from ion channels all the way up to entire ERP’s which we think reveal the most about intelligence processes and how they link to structure/function and at what level of scale.   This has extended in to my being involved in a project which includes automating the processing of large scale neurodynamics in fMRI. i.e. Dynamic Causal modelling (DCM).

When it comes to practical implementation for what is the core “information engine” this is very much harder for a handful of people to prove.  So we are looking to other projects like numenta/deepmind etc which tread a similar path but have focussed on particular circuits rather than all the structures at once.  An example of a project we are considering entering to test if our depth provides any leverage. In this I would be using python and matlab. My co-author is more at ease with C++

<https://www.kaggle.com/c/connectomics>

If the nupic modeling approach is approaching accuracy, it should have some ability to at least understand how to interface with streams of data coming out the hippocampus in for example Ted Bergers projects, and the overall process of the signals here (and in temporal pooling, CLA etc) should also be consistent with DCM data. In summary

1.	DCM data for the most common perceptual processes is now available in population datasets ((Human connectome project) that run in SPM8 and matlab. As I am involved in automation of the data, I maybe able to contribute comparison tests. However I would need to seek permission for that. 

2.	The depth we have gone to, in trying to unravel the physics/systems approach for cortico-limbic “engine” is another angle which I have not seen full exploited in the CLA approach. i.e. Getting into the signal generation at all levels of the system might provide extra leverage or insights.

3.	An adherence for moving AGi models back and forward from neuroscience in a multi-level approach is amazingly under-utilized.  In the computer science courses I am taking producing simple algorithms leads to over-confidence, but in the end we do it all, its then narrow Ai and not taking us anywhere.

## 8. Research

> Submitted by: Micah Blumberg (United States)

[Research connection capabilities between CLAs and biological (wet) neural networks (and spiking ANNs)](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#3-research-connection-capabilities-between-clas-and-biological-wet-neural-networks-and-spiking-anns).

## 9. CLA TALK

> Submitted by: aseem hegshetye (United States)

I would like to build CLA's in heirarchy. Training CLA's on letters and sentences. Higher heirarchies would represent a sentence as whole. They wont change abruptly even when letters in a sentence do. 
Next I would like to get a motor output from those learnt sequences. I would want the computer to talk back with a sentence to the user as a reply to his/her sentence. Precisely building an AI chat bot. But the main focus would be to implement CLA's in heirarchy and generate sentence back from higher order representation as a motor output.

Currently I have finished doing the first half. The algorithm successfully forms higher order representation of a sentence and it doesnt change if we filter some letters. sentences " HOW ARE YOU" and " ARE YOU ASEEM" have totally different representations, but a sentence" HOW ARE YOU ASEEM" have shared bits from both of the above sentences.
thanks

## 10. Insights Into The CLA

> Submitted by: Ruaridh O'Donnell (Scotland, UK)

Hello,
I helped out with the GSoC ideas page before but I've been a bit buried in University work recently. However I've since reworked and updated one of my ideas from the GSoC page. Let me know if you need any other details.

#### General Project Idea:
The algorithm underlying NuPIC is powerful and has a lot of potential. There are many people wanting to use the alogorithm and extend it (sensorimotor, heirarchy, etc.). But to do both of these people must first understand how the algorithm works. However this both takes programming skill and a lot of time.

A deeper understanding of the behaviour of the CLA could be obtained faster with the right tools. A good explanation with interactive diagrams could explain how it works to beginners. And interactive examples to demonstrate its behaviour over different data or parameter settings would be accessible to non programmers. These things aren't easy or fast to explore in NuPIC just now.

#### Project Plan:
After some thought I pared back the aims to this idea - I would aim to make an interactive document to explain the spatial pooler.
This would exaplain how the spatial pooler works (to non programmers) with rich visualisations. It would demonstrate the behaviour, starting at the details of individual synapse permances and working up to broad ideas such as noise invariance, and good parameter values. It would also crucually demonstrate the spatial pooler working over lots of data sets. With good visualisations to see and compare this behaviour.
I would be planning to publish this online for everyone to access (hopefully on the NuPIC github).

#### Benfits To NuPIC:
One of the main advantages of this project would be in helping people new to NuPIC. It would be a useful gap in to bridge the gap between reading about the CLA and seeing it work in code.
Also, examples that are easy to play around with but have powerful visualisations could hopefully benifit the more experienced members of the communnity. Particularly in seeing the SP behaviour over mulitple data sets.
This idea is also rather similar to Subatai's SoNuPIC idea - "Demonstrate the Core Properties of the Spatial Pooler". I would be interesting incorporating more of these ideas if he wanted.

#### Knowledge and Skills Needed:
I worked on this in February, including creating some preliminary visualisations, and I have a rough idea of what would be needed.
Good knowledge of the CLA - I implemented a version of the CLA myself a couple of years ago and spent a summer playing around with it. Although I was mainly implementing and doing a parameter search rather than any very clever. I've also read on intelligence and know the white paper well.
Programming Skill/Language - I'm very comfortable with Mathematica which I use frequently for programming projects. It can run algorithms, run interactive visualisations, and combine these together into documents which can be published on the web. I also have a working knowledge of python.
Knowledge of how to create good visualisations - I'm by no means an expert int this area but I have a good understanding of the concepts. I'm currently reading a very intersting book about learning, which I've found applicable.

#### Mentoring:
This project doesn't have an assigned mentor. However if it's a possibilty, I would be happy to take charge of this project myself, provided I could get some some kind of regular feedback from other people.
This project is quite similar to Subatai's idea though so I would be extremely happy if he or others would be interested as acting as a mentor.

I'm interested in this project and I feel like it could help out a lot of people.
Also If it goes well it could be extended onto the sequence memory part of the CLA. And maybe some of the visualisations could even be helpful in developing the newer additions to the CLA such as temporal pooling and sensorimotor integration.

## 11. Image Interpretation

> Submitted by: Steven Karapetyan (USA)

So I am steering toward Data Visualization and the CLA, using a a generative art Python interpreter ( Nodebox / Processing).  

Purpose of Data visualization and the CLA is for studying and understanding how several algorithms function and how their parameters affect and modify the results in problems of classification, regression, clustering, dimensionality reduction, dynamical systems and reward maximization.

If this is not approved, then either the ML Benchmark or Anomaly Detection will work.

I have the following skills, if I need additional prerequisites I will definitely have time in May to do the studying.

Linear Algebra
Probability/statistics (In Progress)
Differential Equations
Machine Learning in Theory (In Progress)

Basic Programming with C++ / Java (search algorithms, data structures)
Beginner in Python, will do more practice in May.

Basic programming with PHP / SQL

Digital artist and designer for 8 years, if that can be applied anywhere?
Adobe Creative Suite Applications (All of them)

## 12. Core Properties of Spatial Pooling

> Submitted by: Jonathon Cai (USA)

From the idea list ([project 5: demonstrate core properties of SpatialPooler](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#5-demonstrate-core-properties-of-the-spatialpooler))

Initialization:

Declare constants storing values for connectedPerm, COL_CENTER, minOverlap, permanenceInc, permanenceDec, inhibitionRadius, desiredLocalActivity. 

A column should be represented as a C++ struct with a real number colCenter, a pointer potentialSynapses that points to an array of potential synapses, and a hashtable of pointers called connectedSynapses. 

A synapse should be represented as C++ structs with a permanence value and source input index (ints). 

Initialize a number of columns in an array of defined length. So each column will be indexed by its index in the array. Each column should also be initialized with some center value (possibly uniform -- for now, let this number be the same for all columns and stored in COL_CENTER).  Now, initialize an array of potentialSynapses of defined length for each column; point each column's "potentialSynapses" to this array. When initializing each synapse, in order to compute the synapse permanence value, generate a random value near connectedPerm and store it in the synapse. Also, this permanence value should be "close" to colCenter. If the generated permanence value exceeds connectedPerm, add the synapse into the column's hashtable "connectedSynapses" with key as its array index (by making the pointer in the hashtable point to it).   

Define an array of overlap numbers, columnOverlaps, equal in length to the number of columns.

Define a hashtable of activeColumns. 

Define an array of minDutyCycle, activeDutyCycle, overlapDutyCycle, boost, and fieldSizes equal in length to number of columns.

Phase 1:

The overlap is easily calculated by iterating through the hashtable "connectedSynapses" in each
column and adding input(t,s.sourceInput) to the overlap for the appropriate index in columnOverlaps.

Phase 2:

For kthScore, copy the array of overlaps into a new array. Sort in decreasing order in-place, and take the kth index (which is desiredLocalActivity). Store in minLocalActivity.

If overlap of the column satisfies necessary properties, add into activeColumns with key as the column index.

Phase 3:

Update permanence values as necessary. 

Compute neighbors(c) by creating a list of columns within inhibitionRadius of columnIndex of c.
Construct an array containing the active duty cycles of the columns. Then sort in decreasing order. The first index will contain the maximum duty cycle (maxDutyCycle should be implemented as a function performing this operation). 

boost, minDutyCycle, activeDutyCycle, oand overlapDutyCycle are updated accordingly. updateAdctiveDutyCycle will determine if the column is in activeColumns. updateOverlapDutyCycle iwll look if the column's overlap is greater than minOverlap.

Increase permanences by traversing through map of connected synapses and scaling.

Recompute field sizes as necessary in the array (just the length of connectedSynapses), and take average of all elements in the array (this is averageReceptiveFieldSize). Store in inhibitionRadius.

------

This implementation goes off the "spatial pooling implementation and pseudocode" in an article about HTM. It should also be possible to reduce the synapse's permanence. If this is the case, then whenever the synapse's permanence is reduced, to the point where it is no longer connected (i.e. less than connectedPerm), then the synapse must be removed from connectedSynapses.


-----

Credentials, if necessary:

I'm a sophomore at Yale, and I mess around with machine learning and probability theory in my spare time. I intend to double major in Mathematics (Intensive) and Computer Science. An implementation of n-grams using a basic metric, as well as a data analysis project on New Haven real estate, are available on my github (www.github.com/j-cai). I also blog occasionally about my exploits in CS and math (see j-cai.github.io). In addition, I have experience with C++ and Python, as well as experience with algorithms, compilers, networks, formal semantics, and combinatorics, probability, and statistics. This could be a cool project to work on some interesting algorithms and see how they do (and possibly make them better!)

## 13. [Create a compelling NuPIC demo](https://github.com/numenta/nupic/wiki/Season-of-NuPIC-2014-Idea-List#8-create-a-compelling-nupic-demo)

> Submitted by: Julien Hoachuck (United States)

I would like to create a compelling NUPIC demo. The particular focus of this project would be either to predict traffic or play guitar hero. These examples would be compelling in the sense that they would attract the typical individual while being able to showcase the particular attributes that the HTM algorithm has over other machine learning algorithms.

## 14. [(Re)introducing reconstruction to NuPIC](Season-of-NuPIC-2014-Idea-List#6-reintroduce-reconstruction-to-nupic)

> Submitted by: Ross Story

I’m a computational neuroscientist working on a brain-machine interface for stroke rehabilitation and I’d love to apply a reconstruction-capable NuPIC to my thesis. Magnetoencephalography data seems well suited to NuPICs strengths. I’d also like to explore integrating it with ROS for robotics, especially combining the expanded layer V model with a TD style basal ganglia for goal oriented path planning.

My C++ is a bit rusty but I’m excellent with Python and can easily pick up C++ again.