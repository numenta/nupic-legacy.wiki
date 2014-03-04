* * *

Please add your ideas below following the [Idea Template](#wiki-1-idea-template) at the bottom. If you are interested in working on one of the ideas below, please add your name to the *Interested Parties* section of the idea. If you add an idea yourself, please note yourself in the *Proposed by* section. It is okay for the originator of an idea to also be involved in the implementation of the idea. For ideas to be approved, they must be assigned a mentor. 

See the [GSoC Idea List](https://github.com/numenta/nupic/wiki/Google-Summer-of-Code-2014:-Ideas-List-for-NuPIC) for some examples.

* * *

# 1. Idea Template

General description of the idea in 1-3 short paragraphs.

#### Expected Outcome

What is expected for this idea to be considered complete?

#### Knowledge Prerequisite

List of things potential participants will need some experience with for consideration.

- some programming language
- some necessary API
- some particular technology that must be used

#### Difficulty

Beginner, intermediate, expert?

**Mentor:** Name and Github username of mentor (could also include email address or other contact info).
**Proposed by:** Name and contact info of person proposing idea.
**Interested Parties:**
- add your name here
- if you're interested in 
- working on this idea


##2. IDEA

If CLA could be used in layers, with higher order representations being more stable, it may be cool. One thought :suppose we have 3 layers of CLA. The lowest [1] middle [2] and topmost [3].
If there is a sentence "How are you"  . CLA [1] would get a sequence H-O-W  A-R-E  Y-O-U .
CLA[1] will have three patterns symbolizing three letters "H" "O" "W" for first word "HOW". Every cell in CLA[1]would have connections with 'n' random cells in CLA[2] which is higher to CLA[1]. Neurons have lot of connections anyways. Every ON cell in CLA[1] would excite all of its connected cells in CLA[2] putting them in a prediction state. So a pattern "H" "O" "W"  will "together" create many predictive cells in CLA[2]. with local inhibition we choose 'g' number of cells in CLA[2] to represent the word "HOW" as whole. Connections between these 'g' cells and those ON in CLA[1] is strengthened so next time they predict better. Same goes with other two sequences- "A" -"R"-"E" & "Y"-"O"-"U".

Now CLA[2] would have 3 patterns each for a word "HOW" "ARE" "YOU".  Each of these 3 patterns would have 'g' ON cells. Again every cell in every CLA would have connections to 'n' random cells in the higher CLA. ON cells in CLA[2] would excite cells in CLA[3] and local inhibition can choose highest firing 'g' cells to represent the sequence at higher level.

So now we would have the whole sentence "HOW ARE YOU" represented in CLA[3] by 'g' number of cells. Even when letters input on CLA[1] change quickly [ H O W A R E Y O U] CLA[3] will be stable. There can also be connections from cells in CLA[1] to CLA[3] for direct prediction. I have read such things somewhere in neuroscience.

**ASSOCIATIVE MEMORY** ::  cortex layer 1 has long horizontal connections.!!
Three similar CLA blocks lined parallel to the ones described above. These are for answering a question asked.Initially while learning, we answer the question ourself. Suppose the answer to "HOW are you" is as you predicted " I am fine".let These parallel CLA's be named answer_CLA.
Here we have 3 layers too. so answer_CLA[1],answer_CLA[2] & answer_CLA[3]. answer_CLA[[3] being the Topmost. While learning, when we provide an input "I AM FINE" to this parallel line of answer_CLA it goes in the similar way through answer_CLA[1] as "HOW ARE YOU" goes through CLA[1]. 
At the top in answer_CLA[3] we have a group of cells representing "I AM FINE". 
these ON cells in answer_CLA[3] are connected with ON cells in CLA[3].  So next time there is a question " HOW ARE YOU" , we would have a prediction "I am fine".

## EXPECTED OUTCOME:

We can have a program that talks back to us in the way humans do, probably. It may pass the Turing test. We cannot say it understands the language, because for that it needs to be able to express itself in that language and ask questions, but I imagine this would be theoretically more satisfying. This Algorithm is not application specific. answer_CLA could also be trained to make voluntary eye movements, if the visual input is decoded in a way. It could be used in more motor movements driven by input as mentioned by Jeff Hawkins. If eyes know where they are going to move, then first line of CLA would predict what its going to see, or how the input will change !! like If it knows the answer "I AM FINE" it can predict the question "HOW ARE YOU". May be language is an expression of feelings, and if in future we can prototype an Amygdala, or just classify good, bad, happy etc. it might do better.

## Prerequisite:

Passion for Brain Intelligence

## Difficulty:

Extremely Interesting

## Proposed by:
 Aseem Hegshetye  axh118830@utdallas.edu

## Interested Parties:
Aseem Hegshetye

##3. Simple AI for games using nupic
1)The AI for classic game of [pong](http://www.ponggame.org/) can be trained using nupic. Every point on the game screen can be represented in terms of x and y coordinates. Using appropriate encoders, this information can be converted into an input vector. An input vector is sent to the OPF everytime the ball strikes an edge. Multistep prediction can be used to determine the location where the ball will hit the left/right edge and the paddle can be moved to the appropriate position.

2)If the temporal pooler can be used effectively, it would be possible to feed a sequence of arrow key presses to nupic indicating the keys pressed by a human player while playing a racing simulation. The exact sequence of arrow key presses would be different every time the player races that particular track. With some learning, nupic should be able to reproduce the set of sequences to successfully navigate the vehicle through a particular track.

####Expected Outcome :
A pong game where the computer player can defend properly and/or a program that can learn how to navigate a vehicle through a particular track for a racing simulation.

####Knowledge prerequisite :
Python

Pygame/any 2D graphics API in python (if implementing AI for pong)

OPF ( nupic Online Prediction Framework)

####Difficulty :
Intermediate

##**Mentor :**

##**Proposed by : ** Kevin Martin Jose (youcancallmekevin@gmail.com)

##**Interested parties : ** Kevin Martin Jose (youcancallmekevin@gmail.com)