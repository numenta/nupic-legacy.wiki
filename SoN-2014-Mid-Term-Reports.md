# Contents
- [Reconstruction](#reconstruction)
- [Benchmarking and Visualizing HTMs](#benchmarking-and-visualizing-htms)
- [Image Interpretation](#image-interpretation)
- [Insights into the CLA](#insights-into-the-cla)
- [Spatial Pooler OCR](#spatial-pooler-ocr)
- [Simple AI for Games](#simple-ai-for-games)
- [Epilepsy Seizure Prediction](#epilepsy-seizure-prediction)

## Reconstruction

> - Students:
>    - **Brendan Berman** (United States)
>    - **Ross Story**
> - Mentor: **[Marek Otahal](http://github.com/breznak)**

### Repository

<https://github.com/Random-Word/nupic>

### Progress

In the first week I laid out the test script for reconstruction and assessed how much of the required functionality was already present. Only one function — the SP function for conversion from an SDR to an encoder bit string — was missing, and that’s where I ended up stalled.

### Completion

Completion of the project shouldn’t be a problem if I find time to properly work out the best way to go backwards at that step. Once that’s complete reconstruction will work and the final step will be finding out where in the source the other evaluation metrics are and including it with the rest, plus adding any relevant unit tests. I might also include a standardized function in each encoder with a properly chosen distance metric for computing error values appropriate to the input type.

### Blockers

The only issue preventing progress is the aforementioned puzzle. I just need to find the time to solve it.

* * *
**[Back to Top](#contents)**


## Benchmarking and Visualizing HTMs
##### Full Title: _Benchmarking and Visualizing HTMs in JS on MNIST dataset by exploring hyper-parameter space_

> - Student: **Curtis SerVaas** (United States)
> - Mentor: **[Ian Danforth](http://github.com/iandanforth)**

* * *
**[Back to Top](#contents)**

## Image Interpretation

> - Student: **Steven Karapetyan** (USA)
> - Mentor: **[Fergal Byrne](http://github.com/fergalbyrne)**



* * *
**[Back to Top](#contents)**

## Insights Into The CLA

> - Student: **Ruaridh O'Donnell** (Scotland, UK)
> - Mentor: [Chetan Surpur](http://github.com/chetan51)

### Project File Locations

- <https://github.com/rhuairahrighairidh/SoN>

The documentation for the project will be hosted on github as well (in the attached wiki or through IPython notebooks).

### Current Project Status
This project had a delayed start due to Ruaridh being busy with exams but currently it is underway. It’s still in its early stages but the plan has been refined and work is underway. The plan for the project is slightly different from the original description. The focus is now on creating a library of visualisations for use with NuPIC.

### Will Everything Be Finished In Time?
Although this project started later it should still achieve things. There is not any precise amount of work that has to be done to call the project completed. The more time there is the more visualisation can be written. So by August there should be something useful.

### Barriers To Progress
Currently there are no obvious barriers to progress.

* * *
**[Back to Top](#contents)**

## Spatial Pooler OCR

> - Student: **Jim Bridgewater** (United States)
> - Mentor: [Scott Purdy](http://github.com/scottpurdy)

### Progress

Jim recently [posted his own mid-term report](https://drive.google.com/file/d/0B99vQZHZRc_gT0pzd1BBd0UtTkRIX2hYSjZhUWJJbkxkb0Vr/edit?usp=sharing) to the [NuPIC discuss list](http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2014-June/004134.html). That includes an overview of his work so far. Jim has familiarized himself with some of what is available in NuPIC and started to get a simple vision experiment set up. He has worked very independently and picked up the work very quickly. Overall the work is very promising.

### Concerns

There are a few concerns that I have raised with him previously but I don't think they reflect any problem with progress on the core task. Specifically, the model size hasn't reached the "SDR" level. He was working off Ian's first SP demo that only had eight columns. The most recent report was using 62 columns, but that still isn't enough to really achieve the properties of SDRs. Further, with only one column active at a time, the model was likely acting more as a KNN classifier.

But I believe the project is well on its way and we should have a good start point for vision experimentation by the end of the summer.

### Next Steps

Jim has laid out some of his next steps, which I reiterate and expand on here:

1. Increase the model to 2048 columns with 40 active (for now, we can experiment with other numbers in the future but I wouldn't do smaller than this for now).
2. Use the KNNClassifier from NuPIC for training and classifying images.
3. Use a performance metric to determine when the SP has stopped learning instead of a hash, which is not guaranteed to converge and is useless for determining incremental improvement.
4. Build onion charts for evaluating classification tolerance to different types of transformations of images.
5. Use the network API instead of directly instantiating the SP. This will be useful for future experimentation.

* * *
**[Back to Top](#contents)**

## Simple AI for Games

> - Student: **Fernando Martinez** (United States)
> - Mentor: [Matt Keith](https://github.com/keithcom)



* * *
**[Back to Top](#contents)**

## Epilepsy Seizure Prediction

> - Student: **Anubhav Chaturvedi** (India)
> - Mentor: [Matt Taylor](http://github.com/rhyolight)



* * *
**[Back to Top](#contents)**