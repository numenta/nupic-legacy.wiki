[![Video](http://img.youtube.com/vi/sEz8vPdU9VM/hqdefault.jpg)](http://www.youtube.com/watch?v=sEz8vPdU9VM)

## Community Questions / Topics

### Pattern Stability

> I would like to hear Jeff's, Subutai's ideas on whole pattern stability given partial pattern input (along the lines of what has been a hot topic as discussed by Jake, Fergal, Rob, Chetan, Subutai, Feixdong, and myself) ? More specifically, how is 1234ABCD known/stabilized on in a previously trained model, given input beginning with "A" of ...ABCD?
> 
> 1. Given prior training for ABCDEFGH - when starting a fresh input at say D, how do the upper regions stabilize on the ABCDEFGH when all they will see is ...*DEFGH?
> 2. Given two patterns, ABC and ABCDEF - starting on ABC, how do you get it to discern whether it needs to keep matching and extend the recognition to ABCDEF when it may not be desired?
The second was brought up by Jake, the first Rob,Fergal and I have been arguing about since the dawn of humanity 
> 
> - David Ray

### Sensory Motor Work

> I would like to hear about the new sensory-motor work and what to expect in the nupic.research repository.
> - Matt Keith

### Swarming

> If possible as well, I have a series of questions related to swarming in Nupic, or more generally on utilizing adaptive/evolutionary optimization techniques (particle swarm optimization being one example of these techniques) to determine the best model parameters for a region of an HTM network. 
> 
> 1. What was the reasoning for choosing PSO as the technique to determine the model parameters as opposed to other adaptive/evolutionary optimization techniques such as genetic algorithms, simulated annealing, tabu search, genetic programming, etc...?
> 
> 2. Just out of curiousity has anyone had the opportunity to experiment with some of these other techniques (that I have mentioned above) in determining the best model parameters for a region?
> 
> 3. Are there generic model parameters (numeric values) that either through experimentation, common sense, or neuroscience knowledge that you have found that work well regardless of the raw input data, or the application domain in which HTM is being applied to?
> 
> - Rian Shams

Initial response from [Scott](http://github.com/scottpurdy):

I am not sure what the original decision for PSO was but it is one of a set of algorithms that fit our specific problem. Within that set, PSO seems to have the best results:

* http://pgsr.mans.edu.eg/emad-beltagi/Comparison.pdf
* http://swat.tamu.edu/media/90107/hp-paper.pdf

### Geo Spatial

1. Some practical questions I ran into during te hackathon.
- How to handle false positives in processing big data sets.
- How to best handle separation of runs(tracks).

> Egbert Wietses