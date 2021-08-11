# How do I change the grounding?

There are two ways to think of this question.  First, if you want only to select which of the existing Grounders to use when grounding, this is determined in `eidos.conf` with `ontologies.ontologies`.  The value for this key is a list of strings, where the strings correspond to the [user-provided paths to the available ontologies](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/resources/eidos.conf#L42-L48).  By including a path here, the grounder will be enabled and the corresponding groundings will be included in the output.

On the other hand, if you want to implement a new grounder, you would extend the [`EidosOntologyGrounder`](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/groundings/grounders/EidosOntologyGrounder.scala#L22) class.  The main entry points are:

- `groundText`: for when you're (re)grounding a string
- `groundEidosMention`: for when you're (re)grounding an Eidos Mention

These are the things you should override/start with if you want to make a custom implementation.  Do look through the methods available in the super class, though, as there are many things that are likely useful for you.  These include (but are not limited to):

- [`newOntologyGrounding`](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/groundings/grounders/EidosOntologyGrounder.scala#L25): a method that can be used to easily make an instance of our grounding info.  Note that because of the defaults, this can also be used to easily make an empty grounding.
- [`conceptEmbeddings`](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/groundings/grounders/EidosOntologyGrounder.scala#L30): these are the internal representations of the ontology nodes in terms of their examples.  Each node has a `ConceptEmbedding`, which essentially has a name and a vector representation that is more or less the average of the example/definition terms. See [class definition](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/groundings/ConceptEmbedding.scala) for more detail.
- [`conceptPatterns`](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/groundings/grounders/EidosOntologyGrounder.scala#L40): similar to above, each node in the ontology here is represented in terms of its (optional) regex.  Thus, each `ConceptPattern` essentially has a name and an optional array of `Regex`.
- [`groundPatternsThenEmbeddings`](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/groundings/grounders/EidosOntologyGrounder.scala#L83): method that first applies the regexes for the nodes, and then only if no regexes match, tries to ground using the Embeddings.   

# How do I change the rules?

# How can I build a minimal Eidos?