## Problem Description

[From Wikipedia](http://en.wikipedia.org/wiki/Natural_language_processing):

> Natural language processing (NLP) is a field of computer science, artificial intelligence, and linguistics concerned with the interactions between computers and human (natural) languages. As such, NLP is related to the area of human–computer interaction. Many challenges in NLP involve natural language understanding -- that is, enabling computers to derive meaning from human or natural language input.

## Design

NuPIC is not currently tuned for NLP, but should be capable of some basic NLP functions. If letters are used as categories, it should be able to recognize common word and sentence structures. However, without a hierarchy, it will not be able to formulate a deep understanding of input text, because it is limited to one small region of the brain within it's model.

However, there could still be some interesting experiments performed even with this limitation. For example, words would be encoded into SDRs externally, through the [CEPT API](https://cept.3scale.net/docs), and feed directly into the CLA using a "pass-through" encoder. 

### Encoding

A preliminary "Pass-Thru" encoder has been merged into master in [PR #257](https://github.com/numenta/nupic/pull/257), which could be used to pass raw SDRs from CEPT into the CLA. 

## Other sources

The python [Natural Language Tool Kit](http://nltk.org/) has a lot of NLP tools that could make word, sentence, phrase, and term extraction easier for corpus pre-processing.

### Large pre-trained word vector sets from Google 
[https://code.google.com/p/word2vec/](https://code.google.com/p/word2vec/)
(Ian Danforth on the ML)

## History

*Add info here as you try things...*