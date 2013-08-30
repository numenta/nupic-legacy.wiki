## Introduction

The topic of vision (even limited to object recognition) is a huge topic. A detailed description of computer vision, the visual system, or past literature on this topic is well beyond the scope of this wiki page! The goal of this writeup is to document how we might create CLA networks for object recognition using NuPIC. We've limited the focus to network structure, setting up the experiments, evaluating the results, expected results, etc. The details are currently a reflection of experiments done at Numenta through 2011. Over time we hope the community will add to this page and improve the details.  

### The challenge of object recognition

The goal of object recognition is to reliably recognize objects in images. This is a task that humans perform effortlessly but is notoriously difficult for computers. One of the main reasons for this the problem of invariance. No two images of the same object will be identical. It is almost certain that every pixel will be at least slightly different. Even small changes in the physical object (such as a slight 2D rotation) can cause dramatic changes in the pixel representation.

## CLA network design

### CLA network structure and topology

Images are 2D and the visual cortex is arranged in a matching 2D topology. A CLA network for vision should similarly be arranged in a 2D topology. In such a setup, each column has an implicit center point on the image. At the lowest level, each column in the spatial pooler receives input from pixels around that center point (i.e. each column has a "receptive field").  It is ok for multiple columns to have the same center point. 

The temporal pooler similarly should 

Object recognition is an inherently hierarchical task. In the neocortex, the visual system is arranged in a hierarchy. The lowest levels of the visual hierarchy. There are stable concepts at multiple spatial scales.  For example, at a fine scale edges are repeatable common  and to do a good job the CLA network should be hierarchical. 


### Inputs to the CLA network

There are a number of possible ways to feed in image data to a CLA:

a) the simplest approach is to use binary images and feed pixel data directly to the spatial pooler.  Here each pixel is either 0 or 1. Although this method is limited and not likely to lead to practical vision systems, experiments with binary images are much easier to construct and analyze. It is easier to hypothesize what should happen and compare against what actually happened. As such, this approach is very useful for understanding some of the fundamentals as well as debugging code.

b) a more sophisticated approach is to use grey scale images followed by some filtering. There are a number of different filtering schemes that can be used. We have had good success using Gabor filters in the past. One approach is to use a number of different Gabor filters at each location, followed by a threshold. Each filter would be sensitive to a slightly different orientation.  Filters should overlap in orientation discrimination so that, for any given edge, you would have multiple neighboring Gabor filters with responses above threshold. This leads to a coarse distributed input suitable for the spatial pooler.


## History

__TODO__