# Grounding flow

There are two primary places where mentions get grounded: during initial extraction and during regrounding of previously read mentions.
Here is the flow for each, and hopefully it will help you know where to start looking if you need to modify/fix/extend something.

## When grounding happens

### During extraction

Note, for more information about the extraction flow, please [see the Extraction flow wiki page](https://github.com/clulab/eidos/wiki/Extraction-flow).  

During extraction, grounding happens after the Odin Mentions have been mapped to EidosMentions.  This is through application of an [`EidosRefiner`](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/refiners/EidosRefiner.scala), specifically the `OntologyHandler` [refiner](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/refiners/EidosRefiner.scala#L15).  This refiner has an instance of an [`OntologyHandler`](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/groundings/OntologyHandler.scala).  The key method that is applied during grounding is [`OntologyHandler.ground()`](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/groundings/OntologyHandler.scala#L34), which has the EidosMention make its `canonicalForm` (i.e., stripping out stop words and certain POS tags, etc.) using a [`Canonicalizer`](https://github.com/clulab/eidos/blob/wiki1/eidoscommon/src/main/scala/org/clulab/wm/eidoscommon/Canonicalizer.scala) (more or less called [here](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/mentions/EidosMention.scala#L160).).  Then, the mention is grounded to each of the enabled ontologies (which are internally represented as [`OntologyGrounder`](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/groundings/OntologyGrounder.scala#L45) instances. (In practice, I think that all current ontologies are actually instances of the abstract subclass [`EidosOntologyGrounder`](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/groundings/grounders/EidosOntologyGrounder.scala). For more on the different grounders, please see the [Grounders](https://github.com/clulab/eidos/wiki/Grounders) wiki page.

### During regrounding

Regrounding can happen either through an app (see [the reground/ground format for exporting](https://github.com/clulab/eidos/wiki/Exporters#exporter--formats), or it can be called through the REST api available through the webapp.  The [route](https://github.com/clulab/eidos/blob/wiki1/webapp/conf/routes#L14) for this calls [this backend method](https://github.com/clulab/eidos/blob/wiki1/webapp/app/controllers/HomeController.scala#L123), which in turn calls is [`OntologyHandler.reground()`](https://github.com/clulab/eidos/blob/wiki1/src/main/scala/org/clulab/wm/eidos/groundings/OntologyHandler.scala#L53).  During this call, please note that the api receives the _text_ of a previously found mention, meaning that the text will be reprocessed and may result in a different grounding that it was originally given. This api, however, also allows us to reground mentions from other readers, a nice feature.

 