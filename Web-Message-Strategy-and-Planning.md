### Goals

The primary goal of Numenta is to increase the adoption of the usage of the CLA. With regards to the NuPIC project, this translates into two very clear objectives:

1. Increase the number of productive users of NuPIC
2. Increase the number of code contributors to NuPIC

### Assumptions

1. Consumers of Numenta web content can be broken into 5 categories [see below](#roles).
  - Watchers
  - Builders
  - Experimeters
  - Users
1. Consumers will advance through these roles from "Watcher" towards "User" (see the funnel graphic below).
1. Someone in any of the categories above could potentially become a Contributor without advancing through the funnel.
1. Increasing the number of Users will increase the number of Contributors.

Given #4 above, the **primary object should be to increase the number of productive users of NuPIC**.

### Consumer Engagement Funnel

![Engagement Funnel](images/engagement-funnel.jpg)

#### Roles

Below are definitions of roles used in the text and graphic above.

##### Global Roles
<blockquote><dl>
  <dt>Consumer</dt>
  <dd>Any person who could potentially consume Numenta-created web content, including website content on <a href="http://numenta.org">numenta.org</a>, our mailing lists, social networking sites, or Github. This is the broadest category and includes all other categories below.</dd>
  <dt>Contributor</dt>
  <dd>Anyone whos has signed our contributor license and been involved in any code or documentation changes.</dd>
</dl></blockquote>

##### Funneled Roles
<blockquote><dl>
  <dt>Watcher</dt>
  <dd>Visitors to <a href="http://numenta.org">numenta.org</a>, github, or followers of our social media streams. Have not downloaded any code. Either actively researching our theory and technology, or passively consuming social media streams.</dd>
  <dt>Builder</dt>
  <dd>Have download or cloned our codebase, but have not been successful building, running tests, or running sample applications.</dd>
  <dt>Experimenter</dt>
  <dd>Have build NuPIC and run sample apps successfully. Might have attempted to alter experiments, tweak model parameters, or use their own data to get results from NuPIC. Still experimenting with NuPIC. Have not produced much value from the project yet, but still trying to figure it out.</dd>
  <dt>User</dt>
  <dd>Have created something valuable to them using NuPIC. Users are people who are using their down data and solving a problem with the codebase. </dd>
</dl></blockquote>

### Advancing Consumers Through the Funnel

As shown it the above graphic, various obstacles restrict unfettered flow of consumers through the funnel from one role to the next.

#### Watcher ⟹ Builder Obstacles

- doesn't understand what NuPIC is
- doesn't agree that the CLA is a viable and useful technology, and would rather pursue traditional AI
- can't find what they're looking for, for example:
  - an answer to a specific question
  - a place to start a conversation on a topic
  - the codebase itself
  - confirmation that this project is the same project hinted at in Jeff's book, _On Intelligence_
- will not consider the CLA until it has been published in a peer-reviewed journal

#### Builder ⟹ Experimenter Obstacles

- instructions are too hard to follow, or they take too long to implement
- instructions simply don't work for their environment 
  - python 2.7 on OS X
  - C compiler doesn't work
- doesn't agree with the build setup and approach (for example, some people don't like being forced to set ENV variables)

#### Experimenter ⟹ User Obstacles

- confusion about how to set up model parameters
- results are too hard to interpret
- results are not good enough or unexpected
  - CLA might not see any patterns, but Experimenter cannot tell if that is the case
  - data may be noisy and require aggregation or cleanup
- can't figure out how to properly set up anomoly detection
- can't understand the CLA representation of the data stream


## Road Map

> Placeholder

