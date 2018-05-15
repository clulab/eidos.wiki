The revised JSON-LD output format for Eidos is documented in the two tables below.  An example follows to illustrate some of the notation, which just mimics JSON. [] indicates an array, {} indicates a map, and @id(Word) expands to something like "@id" : "_:Word_1".

Note: Recent changes are indicated with **bold** text.  The example further below does not yet match the tables.

|Name|Property|Type|Description|
|---|---|---|---|
|Corpus|@type|"Corpus"|A corpus is typed.|
||documents|[Document]|It has a list of documents|
||extractions|[Entity or Event]|and a set of mixed extracted entities and events.|
|Document|@type|"Document"|A document is typed|
||@id|IRI|and provided an ID.|
||title|string|It has a title,|
||**text**|string|some text,|
||**location**|string|a human-interpretable indication of where the text was found,|
||sentences|[Sentence]|a list of sentences,|
|Sentence|@type|"Sentence"|A sentence is typed|
||@id|IRI|and provided an ID.|
||text|string|It has a text,|
||words|[Word]|a list of words,|
||dependencies|[Dependency]|and a set of universal enhanced dependencies|
|Word|@type|"Word"|A word is typed|
||@id|IRI|and provided an ID.|
||text|string|It has a text,|
||tag|string|a tag from the Penn Treebank tag set,|
||entity|string|an entity type,|
||startOffset|integer|an inclusive, 0-based index of the first letter of the word in the text,|
||endOffset|integer|an exclusive, 0-based index of the last letter of the word,|
||lemma|string|a lemma,|
||chunk|string|and a chunk.|
|Dependency|@type|"Dependency"|A dependency is typed.|
||source|{@id(Word)}|It has a source ID referring to a Word,|
||destination|{@id(Word)}|a destination ID referring to a Word,|
||relation|string|and a relation.|
|Entity|@type|"Entity"|An entity is typed|
||@id|IRI|and provided an ID.|
||labels|[string]|It has a list of labels,|
||text|[string]|a text,|
||rule|[string]|a rule,|
||canonicalName|string|a canonical name,|
||grounding|[Grounding]|a list of groundings,|
||provenance|[Provenance]|a set of provenance values,|
||**type**|string|?a description of type from the list below,?|
||**mentions**|[Mention]|a list of mentions,|
||state|[State]|and a set of states.|
|Event|@type|"Event"|An event is typed|
||@id|IRI|and provided an ID.|
||labels|[string]|It has a list of labels,|
||text|string|a text,|
||rule|string|a rule,|
||canonicalName|string|a canonical name,|
||grounding|[Grounding]|a list of groundings,|
||provenance|[Provenance]|a set of provenance values,|
||trigger|Trigger|a trigger,|
||type|string|a description of type from the list below,|
||arguments|[Argument]|and a list of arguments.|
|Grounding|@type|"Grounding"|A grounding is typed.|
||ontologyConcept|string|It has an ontology concept|
||value|string|and a matching value.|
|Provenance|@type|"Provenance"|A "provenance" is typed.|
||document|{@id(Document)}|It has a document ID referring to a Document,|
||**documentCharPositions**|[Interval]|an interval for characters within the document,|
||sentence|{@id(Sentence)}|a sentence ID referring to a Sentence,|
||**sentenceWordPositions**|[Interval]|and an interval for words within the sentence.|
|**Mention**|**@type**|{@type(Mention)}|A mention is typed.|
||**provenance**|Provenance|It has a provenace value|
||**text**|string|and a text.|
|Interval|@type|"Interval"|An interval is typed.|
||start|integer|It has an inclusive, 1-based index of the first word of the interval in the sentence|
||end|integer|and an inclusive, 1-based index of the last word.|
|State|@type|"State"|A state is typed.|
||type|string|It has an Eidos type such as INC, DEC, or QUANT,|
||text|string|a text,|
||provenance|[Provenance]|a set of provenance values, currently unused,|
||modifiers|[Modifier]|and a set of modifiers.|
|Modifier|@type|"Modifier"|A modifier is typed.|
||text|string|It has a text,|
||provenance|[Provenance]|a set of provenance values, currently unused,|
||intercept|double|an intercept,|
||mu|double|a mu,|
||sigma|double|and a sigma.|
|Trigger|@type|"Trigger"|A trigger is typed.|
||text|string|It has a text|
||provenance|[Provenance]|and a set of provenance values.|
|Argument|@type|"Argument"|An argument is typed.|
||type|string|It has a description of type from the table below,|
||value|{@id(Entity or Event)}|and an ID referring to the entity or event.|


|Event type|Argument type|Notes|
|---|---|---|
|"causation"||This is a directed event.|
||"cause"|This source may appear multiple times.|
||"effect"|This destination may appear multiple times.|
|"correlation"||This is an undirected event.|
||"argument"|The argument must appear multiple times.|
|**"unification"**||This is an undirected event.|
||**"argument"**|The argument must appear multiple times.|
|[general]||Additional, optional arguments may appear beside required arguments.|
||"time"|This is a temporal description of the event.|
||"place"|This is a spatial description of the event.|

This example shows valid JSON-LD syntax and links between elements, even though the linguistic analysis is fabricated.

```JSONLD
{
  "@context" : {
    "Argument" : "https://github.com/clulab/eidos/wiki/JSON-LD#Argument",
    "Corpus" : "https://github.com/clulab/eidos/wiki/JSON-LD#Corpus",
    "Dependency" : "https://github.com/clulab/eidos/wiki/JSON-LD#Dependency",
    "Document" : "https://github.com/clulab/eidos/wiki/JSON-LD#Document",
    "Entity" : "https://github.com/clulab/eidos/wiki/JSON-LD#Entity",
    "Event" : "https://github.com/clulab/eidos/wiki/JSON-LD#Event",
    "Interval" : "https://github.com/clulab/eidos/wiki/JSON-LD#Interval",
    "Modifier" : "https://github.com/clulab/eidos/wiki/JSON-LD#Modifier",
    "Provenance" : "https://github.com/clulab/eidos/wiki/JSON-LD#Provenance",
    "Sentence" : "https://github.com/clulab/eidos/wiki/JSON-LD#Sentence",
    "State" : "https://github.com/clulab/eidos/wiki/JSON-LD#State",
    "Trigger" : "https://github.com/clulab/eidos/wiki/JSON-LD#Trigger",
    "Word" : "https://github.com/clulab/eidos/wiki/JSON-LD#Word"
  },
  "@type" : "Corpus",
  "documents" : [ {
    "@type" : "Document",
    "@id" : "_:Document_1",
    "title" : "Example Document",
    "sentences" : [ {
      "@type" : "Sentence",
      "@id" : "_:Sentence_1",
      "text" : "Hello , world !",
      "words" : [ {
        "@type" : "Word",
        "@id" : "_:Word_1",
        "text" : "Hello",
        "tag" : "UH",
        "entity" : "O",
        "startOffset": 0,
        "endOffset" : 5,
        "lemma" : "hello",
        "chunk" : "B-ADVP"
      }, {
        "@type" : "Word",
        "@id" : "_:Word_2",
        "text" : ",",
        "tag" : ",",
        "entity" : "O",
        "startOffset" : 5,
        "endOffset" : 6,
        "lemma" : ",",
        "chunk" : "O"
      }, {
        "@type" : "Word",
        "@id" : "_:Word_3",
        "text" : "world",
        "tag" : "NN",
        "entity" : "O",
        "startOffset" : 7,
        "endOffset" : 12,
        "lemma" : "world",
        "chunk" : "B-NP"
      }, {
        "@type" : "Word",
        "@id" : "_:Word_4",
        "text" : "!",
        "tag" : ".",
        "entity" : "O",
        "startOffset" : 12,
        "endOffset" : 13,
        "lemma" : "!",
        "chunk" : "O"
      } ],
      "dependencies" : [ {
        "@type" : "Dependency",
        "source" : {
          "@id" : "_:Word_3"
        },
        "destination" : {
          "@id" : "_:Word_1"
        },
        "relation" : "discourse"
      }, {
        "@type" : "Dependency",
        "source" : {
          "@id" : "_:Word_3"
        },
        "destination" : {
          "@id" : "_:Word_2"
        },
        "relation" : "punct"
      } ]
    } ]
  } ],
  "extractions" : [ {
    "@type" : "Entity",
    "@id" : "_:Entity_1",
    "labels" : [ "NounPhrase", "Entity" ],
    "text" : "world",
    "rule" : "simple-np",
    "canonicalName" : "world",
    "grounding" : [ {
      "@type" : "Grounding",
      "ontologyConcept" : "/entities/human/livelihood",
      "value" : 0.47524851930210044
    }, {
      "@type" : "Grounding",
      "ontologyConcept" : "/entities/human/financial/economic/economy",
      "value" : 0.4713680118187502
    } ],
    "provenance" : [ {
      "@type" : "Provenance",
      "document" : {
        "@id" : "_:Document_1"
      },
      "sentence" : {
        "@id" : "_:Sentence_1"
      },
      "positions" : {
        "@type" : "Interval",
        "start" : 3,
        "end" : 3
      }
    } ],
    "states" : [ {
      "@type" : "State",
      "type" : "INC",
      "text" : "Hello",
      "modifiers" : [ {
        "@type" : "Modifier",
        "text" : "world",
        "intercept" : 0.6154,
        "mu" : 1.034E-5,
        "sigma" : -0.001123
      } ]
    } ]
  }, {
    "@type" : "Event",
    "@id" : "_:Event_1",
    "labels" : [ "Causal", "DirectedRelation", "EntityLinker", "Event" ],
    "text" : "Hello",
    "rule" : "dueToSyntax1-Causal",
    "canonicalName" : "hello",
    "provenance" : [ {
      "@type" : "Provenance",
      "document" : {
        "@id" : "_:Document_1"
      },
      "sentence" : {
        "@id" : "_:Sentence_1"
      },
      "positions" : {
        "@type" : "Interval",
        "start" : 1,
        "end" : 1
      }
    } ],
    "trigger" : {
      "@type" : "Trigger",
      "text" : "world",
      "provenance" : [ {
        "@type" : "Provenance",
        "document" : {
          "@id" : "_:Document_1"
        },
        "sentence" : {
          "@id" : "_:Sentence_1"
        },
        "positions" : {
          "@type" : "Interval",
          "start" :3,
          "end" : 3
        }
      } ]
    },
    "type" : "causation",
    "arguments" : [ {
      "@type" : "Argument",
      "type" : "cause",
      "value" : {
        "@id" : "_:Entity_1"
      }
    }, {
      "@type" : "Argument",  
      "type" : "effect",
      "value" : {
        "@id" : "_:Event_2"
      }
    } ]
  }, {
    "@type" : "Event",
    "@id" : "_:Event_2",
    "labels" : [ "Correlation", "UndirectedRelation", "EntityLinker", "Event" ],
    "text" : "world",
    "rule" : "dueToSyntax1-Causal",
    "canonicalName" : "world",
    "provenance" : [ {
      "@type" : "Provenance",
      "document" : {
        "@id" : "_:Document_1"
      },
      "sentence" : {
        "@id" : "_:Sentence_1"
      },
      "positions" : {
        "@type" : "Interval",
        "start" : 3,
        "end" : 3
      }
    } ],
    "trigger" : {
      "@type" : "Trigger",
      "text" : "Hello",
      "provenance" : [ {
        "@type" : "Provenance",
        "document" : {
          "@id" : "_:Document_1"
        },
        "sentence" : {
          "@id" : "_:Sentence_1"
        },
        "positions" : {
          "@type" : "Interval",
          "start" : 1,
          "end" : 1
        }
      } ]
    },
    "type" : "correlation",
    "arguments" : [ {
      "@type" : "Argument",
      "type" : "argument",
      "value" : {
        "@id" : "_:Event_1"
      }
    }, {
      "@type" : "Argument",
      "type" : "argument",
      "value" : {
        "@id" : "_:Entity_1"
      }
    } ]
  } ]
}
```
