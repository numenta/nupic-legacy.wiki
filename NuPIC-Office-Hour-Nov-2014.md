[Join the Office Hour here](https://plus.google.com/b/100642636108337517466/events/c1vr7740d1cco8oo54idjntb0dk).

## Community Questions / Topics

1. Do you feel that any elements within nupic.research are becoming concrete? (As in, likely to show up in the version released to nupic?) Or maybe any concepts or ideas becoming concrete? ...or Solid?  ... or even Opaque?  _cogmission_

2. I would like to hear some details about the CLA algorithm with combined spatial pooling with temporal pooling that is described here: [New Idea Number 2](https://github.com/numenta/nupic/wiki/New-Ideas-About-Temporal-Pooling). Perhaps we could go over an example of this? In original January email thread on this topic I saw a discussion about creating diagrams / explanations of this, has anything been created and published? Also, I'd be interested to hear about the other SLAP experiments, one being described already in this [blog post](http://numenta.com/blog/learning-through-active-exploration.html). What are your future research directions in the sensory-motor area? Thank you, _Ryan McCall_

3. I will want to discuss sensorimotor integration and goal seeking. Not so much technical details, more as to what approaches to take. E.g. at the whiteboard session in the hackathon, Jeff said ["what's really needed is a clear problem statement"](http://www.youtube.com/watch?v=HRwf2uQTiWU#t=1185).

  One suggestion is to take inspiration from the [academic community of agent research](http://www.springer.com/computer/ai/journal/10458). (As an aside, from single agents you can also quickly scale up to multi-agent systems, allowing tackling problems in larger scope without resorting to yet unsolved problem of hierarchy.)

  Another suggestion is to take inspiration from the practitioner community of [reactive programming](http://en.wikipedia.org/wiki/Reactive_programming). _Rik_

4. I would like to ask Jeff to comment on the work done by Felix Andrews and [posted on October's Theory list](http://lists.numenta.org/pipermail/nupic-theory_lists.numenta.org/2014-October/001447.html ).


  It appears that this "generalising on common context" or some very similar mechanism makes a lot of sense considering how humans generalise, not only in language but probably vision too. 

  The mechanism appears simple and straightforward both from the biological and the theoretical prospective so i would like to hear what Jeff has to say about it. 

  A similar mechanism was suggested a few months ago by Fergal/Rob Freeman but it didn't get any attention it appears, quoted below:

  One possible way to pool based on common context is as Fergal described
  > earlier -- if cells that are predictive (depolarized) were to be given a
  > competitive advantage toward being activated by the spatial pooler, then
  > the SDR that is activated for a particular sequence element would be biased
  > toward incorporating part of the representation of what was expected to be
  > in that position in the sequence, due to prior learning. So, say the
  > sequence ABC is presented repeatedly, and then ABD is presented. The SDR
  > created for D by the spatial pooler would then incorporate some of the "on
  > bits" (active cells) that are part of the representation for "C", because
  > "C" would be strongly predicted at that sequence location and so the cells
  > that make up its representation would be depolarized and biased toward
  > activating.

  __Kevin Mendley__
