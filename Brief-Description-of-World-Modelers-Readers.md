This document summarizes in plain language the information that is produced by (most) World Modelers readers. Please note that a formal description of the corresponding JSON format is listed in [[this document|JSON LD2]]. 

In general, most readers produce entities and events that connect them. We describe both types below.

## Entities

An entity is a thing that [exists as itself, as a subject or as an object, actually or potentially, concretely or abstractly, physically or not](https://en.wikipedia.org/wiki/Entity). These concepts are typically mentioned in text as nominal phrases. 
For example, in the sentence _"The decrease in rainfall caused significantly increased poverty in South Sudan."_ the phrases _rainfall_, _poverty_ and _South Sudan_ might be identified by a reader as relevant entities. 

Readers may rely on various strategies to identify relevant entities. For example, [Eidos](https://github.com/clulab/eidos), the University of Arizona reader, relies mostly on syntactic hints to identify entities. The BBN reader relies on [named entity recognition](https://en.wikipedia.org/wiki/Named-entity_recognition), which processes text as a sequence of words, to identify entities.