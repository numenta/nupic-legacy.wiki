# Season of NuPIC 2014 Student Submissions

## Simple AI for games using nupic

> Submitted by: Fernando Martinez (USA)

I am very interested in the simple AI for games using NuPIC being proposed by Kevin Martin Jose. If I remember correctly this is being based on a paper written by a group called DeepMind where they use their DeepQLearning algorithm to play six different Atari games with some success on some games. I am currently working on implementing their algorithm for the game Atari Asteroids in C++. I also have other training algorithms involving using a finite state machine to create neural network training data, this might be used as a form of weight initialization. I have high level insight on playing games competitively from when I used to play fighting games during my spare time. I know many methods used by humans which I think will be helpful to improving the DeepQLearning reinforcement learning algorithm.

## Anomaly Detection of Electrocardiograms

> Submitted by: Pedro Tabacof (Brazil)

Based on idea nº7 (Anomaly Detection Example Application), I propose to apply NuPIC to detect anomalies of ECG (electrocardiogram) signals.

I could compare my results to this peer-reviewed article, which references a public dataset of regular and anomalous ECG signals: Chuah, Mooi Choo, and Fen Fu. "ECG anomaly detection via time series analysis." Frontiers of High Performance Computing and Networking ISPA 2007 Workshops. Springer Berlin Heidelberg, 2007. http://www.cse.lehigh.edu/~chuah/publications/wish07_anomaly.pdf

I could also evaluate whether this could be done in real-time for possible medical applications. If there is remaining time, I also would like to compare NuPIC to a different approach, such as Echo State Networks, which is a technology I intend to work with on my master thesis at the State University of Campinas (unfortunately there is little chance I could work with NuPIC on my masters degree).

## Reconstruction for NuPIC

> Submitted by: Brendan Berman (United States)

I'm interested in project 6 on the idea list wiki page. 

My plan of action to tackle this project is to start by working though some of the examples, writing my own simple NuPIC based programs and reading through a significant portion of the source code in nupic.core, which will give me how the code is structured and worked with.  Ideally I will accomplish this by May 1.  Then I'll work with my mentors trying to gain a deep understanding of the theory behind reconstruction and how it was previously accomplished with the 'Classifier' code. After evaluating the 'Classifier' to see what does and does not work, I'll follow TDD principles to get a minimum viable product and then continue optimize the solution.

## Spatial Pooler OCR

> Submitted by: Jim Bridgewater (USA)


I am interested in working on optical character recognition (OCR) in order to enable searching for words in scanned images of paper documents.  This could be accomplished by converting all document images to text files and searching with existing search tools, but a more interesting approach is to create an intelligent search tool that can find words in graphic images, many of which are not images of documents and cannot be converted to a text format in any meaningful way.

The repeatability of scanning a document with a bed scanner provides an excellent platform for testing the spatial pooler's sensitivity to similar inputs.  Two images of the same document can be almost identical when the document is not disturbed between scans and the same scanner settings are used.  Variations between images of the same document can be quantified when different scanner settings are used to produce those variations.  Image resolution, gamma, brightness and contrast can all be quantifiably controlled in a scanner front-end like XSane.  Real-world variation can also be introduced by removing and then replacing the document in the bed scanner between scans resulting in small changes in the placement and orientation of the document that would be difficult reproduce via software modification of the image data.

Scanning a document at different resolutions provides a means to test the spatial pooler's ability to store invariant forms.  Due to their resolution differences, these images will provide very different inputs to the spatial pooler even though the desired output is the same. I spent some time writing python code to parse JPEG images of documents into lines of text and then individual characters and the problem of how to identify a letter regardless of its size/resolution is a challenging problem that is in need of a good solution.

The spatial pooler's sensitivity to noise can be tested by modifying the image data to introduce noise. This could be as simple as changing pixel values by random amounts or it could get as elaborate as time allows for the development of image processing software that reproduces effects seen in real documents like non-uniform fading over time that resulted in a document with lighter print at the top and darker print at the bottom.

This project would also provide a means to test the capacity of the spatial pooler.  The tremendous number of fonts available today provides a nearly endless supply of characters for the training of an optical character recognition HTM.


## Epilepsy Seizure prediction Using NuPIC

> Submitted by: Anubhav Chaturvedi (India)

Please find the full proposal here - https://docs.google.com/document/d/1_sUWQWa-oJLZApOESP9eNMWsrtCust8h9meLB4R8MKY/edit?usp=sharing

The sudden and seemingly unpredictable occurrence of seizures is the most compromising aspect of a disease like epilepsy. It affects life of numerous patients worldwide just because of the fear of seizure at a wrong place and time. Recent studies have indicated that there is a change in brain activity minutes or even hours before the actual seizure takes place. Such activity can be measured using continuous EEG recording. The algorithms so far have been unable to produce acceptable results. Because of the huge variety in EEG patterns of different patients, most of these algorithms generated some acceptable result when tweaked for individuals. There has also been a significant lack of statistical verification of existing techniques.

This projects proposes the use of NuPIC to read multichannel EEG input and predict the ictal event. NuPIC is primarily focussed on online learning and this problem seems to be a good fit for the platform. Advances in this project will not only provide great boost to the community but also help numerous epilepsy patients lead a much better life.

## Benchmarking and Visualizing HTMs in JS on MNIST dataset by exploring hyper-parameter space 

> Submitted by: Curtis SerVaas (United States)


Title: 
Benchmarking and Visualizing HTMs in JS on MNIST dataset by exploring hyper-parameter space 

What: 
This is a combination of ideas 1, 5, and 8 in the SON idea list. 

This link is an implementation of Deep Neural Networks in JS that allows the user to tune the hyper-parameters in real time, as well as see some of the properties of the DNN in real-time. 
http://cs.stanford.edu/people/karpathy/convnetjs/demo/mnist.html

This is a draft of a paper on exploring the hyper-parameter space of neural-networks: 
https://github.com/mnielsen/nnlsv

I would like to create a JS implementation of the CLA algorithm that combines the ideas in the previous two links. 

It will visualize the SDRs of the network in real-time like in the Cerebro demo https://www.youtube.com/watch?v=WQWU1K5tE5o&feature=youtu.be. So, we'll be able to answer questions like: 
0. "Trained vs an untrained SpatialPooler: how do the SDR’s differ?" 
1. "Impact of similar inputs: how does the output change as inputs have varying levels of similarity?" Also, how similar are the SDR's for similar inputs? 

In addition, it will explore and visualize hyper-parameter space by plotting accuracy of prediction as a function of number of columns, sparsity, and increment decrement ratios. 

While implementing these features, I will write lots of good documentation in workflowy. 
To see what this might look like, here's my in-progress summary of "On Intelligence" in workflowy: 
https://workflowy.com/shared/f51215da-01ef-0aa7-5ad1-63290adbf5a1/

I think workflowy is a really awesome tool for groking things faster. I use it to take notes on pretty much everything I read. However, it has several limitations such as the fact that it is a tree rather than a general graph, and it doesn't have revision control ,which is why I'm currently working on creating an open source implementation that has those features (and more) (see below). 


Why? 
0. Greatly Increase the usability of the CLA algorithm. https://github.com/numenta/nupic/wiki/2014-Goals-For-NuPIC
1. Serve as a benchmark of the classification accuracy of the CLA algorithm on the MNIST dataset. I will survey the literature on benchmarking so as to follow best-practices: 
http://page.mi.fu-berlin.de/prechelt/NIPS_bench.html
2. Demonstrate the core properties of the spatial pooler. 
3. It will be a compelling Nupic demo. 

Experience: 
0. Have read On Intelligence and the CLA white-paper. 
1. Have implemented Decision trees as part of the CS 390 course at Purdue. 
https://www.cs.purdue.edu/homes/neville/courses/390DM/schedule.html
2. Have implemented PGMs for OCR as part of the Cousera PGM class. 
coursera.org/course/pgm
3. Founded an early-stage open source project: https://github.com/CurtisSV/ndentJS/settings
4. App Academy graduate: appacademy.io

## Research connection capabilities between CLAs and biological (wet) neural networks (and spiking ANNs)

> Submitted by: Felix Lanzalaco (scotland)

Hi, i am  Felix Lanzalaco, working towards a PhD in computational neuroscience at Open university UK.  My main focus is to find the bridge between AGi and brain simulation/emulation, and I have just co-authored a couple of publications due to be published shortly in special edition of Journal of Artificial General Intelligence edited by Randal Koene. These aim to dig out the brains core “information engine”.  Preprint of one of these here. We reference Hawkins and Hinton several times.

https://docs.google.com/file/d/0B_wcM5ZfmEE5MVZXM3lwUTdwMTg/edit

Our approach is that we look at the brain in a multi-level view which includes the entire cortical and all limbic modules overall structure. For this reason our premise is these are all tightly integrated at the cortical/limbic level so if we focus on parts (including cortex as a part) we wont understand the engine fully as a system. The justification too lengthy to get into here, but is in the paper. Simply put the evolutionary study of structures finds we do not have a cortex which grew over a limbic system, rather they evolved cohesively together and scale together. This is a potential game changer, for cortically focused projects.

Our aim then meets back with numenta, to define the computing principles right back down to the underlying microcircuits. The bridging language to simplify this is to find the mathematical and physical approach for the study of the signals themselves from ion channels all the way up to entire ERP’s which we think reveal the most about intelligence processes and how they link to structure/function and at what level of scale.   This has extended in to my being involved in a project which includes automating the processing of large scale neurodynamics in fMRI. i.e. Dynamic Causal modelling (DCM).

When it comes to practical implementation for what is the core “information engine” this is very much harder for a handful of people to prove.  So we are looking to other projects like numenta/deepmind etc which tread a similar path but have focussed on particular circuits rather than all the structures at once.  An example of a project we are considering entering to test if our depth provides any leverage. In this I would be using python and matlab. My co-author is more at ease with C++

https://www.kaggle.com/c/connectomics

If the nupic modelling approach is approaching accuracy, it should have some ability to at least understand how to interface with streams of data coming out the hippocampus in for example Ted Bergers projects, and the overall process of the signals here (and in temporal pooling, CLA etc) should also be consistent with DCM data. In summary

1.	DCM data for the most common perceptual processes is now available in population datasets ((Human connectome project) that run in SPM8 and matlab. As I am involved in automation of the data, I maybe able to contribute comparison tests. However I would need to seek permission for that. 

2.	The depth we have gone to, in trying to unravel the physics/systems approach for cortico-limbic “engine” is another angle which I have not seen full exploited in the CLA approach. i.e. Getting into the signal generation at all levels of the system might provide extra leverage or insights.

3.	An adherence for moving AGi models back and forward from neuroscience in a multi-level approach is amazingly under-utilized.  In the computer science courses I am taking producing simple algorithms leads to over-confidence, but in the end we do it all, its then narrow Ai and not taking us anywhere.

Felix Lanzalaco
Open University
Milton Keynes, UK.


## Research

> Submitted by: Micah Blumberg (United States)

3. Research connection capabilities between CLAs and biological (wet) neural networks (and spiking ANNs)
This is more of a research idea. As HTM/CLA is a very strongly nature-human neocortex inspired model, it would be interesting to evaluate (theoretically and on practical real data) its capability to communicate with real (human, wet, biological) neural networks. This could be very interesting for medical/"cyborg" research.

Expected Outcome

provide capability to operate between two different neural networks models (CLA-spiking NNS) - an encoder (?)
model the communication between CLA and "biologically complex, accurate NNs" (SNNs, other advanced architectures, project BlueBrain) artificial NN models
model ability of CLA to process biologically obtained (from a neural field brain probe) data
write a paper about the research
Knowledge Prerequisites

strong background in AI and biology
good knowledge of HTM/CLA theory
(medium) programming needed to conduct the experiments
proactive attitude (to obtain the data, etc)
Difficulty

Mentor: from dept. Cybernetics, CTU

Proposed by: Marek Otahal (~breznak)

Interested parties: Marek Otahal (~breznak)
