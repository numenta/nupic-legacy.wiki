[Join the Office Hour here](https://plus.google.com/b/100642636108337517466/events/c89fj875svdde9si3dffkq373s0).

## Community Questions / Topics

1. About one year ago , Jeff shared [new ideas on Temporal pooling](https://github.com/numenta/nupic/wiki/New-Ideas-About-Temporal-Pooling). What is the current status on these ideas, have they made their way into implementations. 
Further, How is sensorimotor integration making its way into the Temporal memory . I see we have an [experimental implementation here](https://github.com/numenta/nupic.research/tree/ebd6806275dd3e07b99c106e617e5607d6ebdb29/sensorimotor), is there any further progress

    - _Chandan Maruthi_

2. There is a modification to allow a HTM region to directly accept floating-point values, despite the SDRs being binary. Would it be possible to get such an feature as an option in NuPIC, despite possible biological implausibility (I don't know if it is plausible or not)? I would like to make my reinforcement learner run on NuPIC as well, but I would also like to test it on more complex image recognition style tasks. Can the existing encoders already handle image information? Second question: I don't know if you saw [my blog post](https://cireneikual.wordpress.com/2015/01/08/continuous-htm-multiple-layers-and-reinforcement-learning/), but I am using HTM for the routing of a standard neural network to approximate a Q function. This can also be used to perform classification tasks (I tried it on a Kaggle competition). Would you consider using something like this to post some benchmarks on MNIST or a time series task? I am confident that it would perform very well, considering that the world record at least at one point was held by a system that uses "sparse codes" similar to SDRs (by Yann Lecun).

    - _Eric Laukien_