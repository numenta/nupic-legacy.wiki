[Join the Office Hour here](https://plus.google.com/b/100642636108337517466/events/coa4pgrhc4un1lk777ehcsr08gg).

## Community Questions / Topics

- A good opportunity to plug the IRC channel again once in a while. Those who enjoy live interaction of the office hours kind probably also enjoy live chat on IRC but may not know about it. -- _Rik-who-has-an-IRC-client-implanted-in-his-forehead_

1. When a column sees new input for the first time all the cells in the column become active.  Once that input becomes part of a predicted pattern only one of the cells will be in a predicted or active state.  How does a column choose which cell is going to represent the expected input?  Is it based on connections to cells in different columns?

    - _Michael Kompanets_

2. How do we allow new learning to happen whilst *guaranteeing* the retention of valueable old learning in a NuPIC network? Are there examples of NuPIC networks 'forgetting' older learning?  Has this been problematic for anyone yet?

    > Background:  People can remember things that they learned years previously whilst continuing to learn new things. The current HTM implementation does not do this automatically because the permanence values of connectedSynapses are decremented during learning when they are not active, also a cell's connectedSynapses may be recycled (by boosting) if their activity falls below the minDutyCycle. Newer learning will overwrite older learning that has not been active in a while, and though this is tunable by changing permanenceDec and minDutyCycle() values, older learning will eventually be recycled.
    > 
    > Possible answers (no particular order):
    > 
    > a) Save older learning by saving a copy of the NuPIC network. This requires no reprogramming, but it does require operator intervention.
    > 
    > b) Build NuPIC networks large enough so that past learning is rarely 'forgotten'.   This requires no reprogramming, but the needed computing resources appear to be impractical for larger networks.
    > 
    > c) When learning is needed within an already valuable NuPIC network, expand the network by adding a new sets of regions, then allow learning to occur only on the new regions. This requires operator intervention, and some reprogramming to enable region-specific learning flags.
    > 
    > d) Alter the HTM algorithms to allow 'locking-in' of synapses once they have reached a certain combination of permanence, activity, and duration so that the synapses are not recycled. This requires some reprogramming, zero operator intervention, but will result in some NuPIC regions that become 'full' of locked-in synapses.

    - Michael Roy Ames


3. I've heard that the "proper" temporal pooling implementation is the missing critical feature, holding people back from doing great things with Nupic. Is that true? If yes, is this task being planned/worked on? I looked at the roadmap (http://status.numenta.org/roadmap), and I don't see anything about that. Is there a different roadmap with the conceptual development plan? 

    - Michael Klachko