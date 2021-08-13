# Exporters

One key element of any good information extraction pipeline is the ability to export the found information.  In Eidos, there are several ways to export mentions, depending on your needs.  Some of these are standalone apps, while others are implemented as [`Exporters`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/Exporter.scala) and used within an app by being specified in `eidos.conf`.  Here are some of the more useful apps/formats.

## Apps

By far my favorite two apps for general purpose needs are [`ExtractAndExport`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/apps/extract/ExtractAndExport.scala) and [`ReconstituteAndExport`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/apps/reconstitute/ReconstituteAndExport.scala).  The former is used when you want to go from text to mentions, the latter when you already have mentions (as [jsonld](https://github.com/clulab/eidos/wiki/JSON-LD)) and need to re-process and re-export them (in the same or different format).
For each of these, you can specify one or more export formats and they will magically appear.  See format descriptions below.

Other apps are plentiful and useful.  Keith has done a fantastic job adding [READMEs](https://github.com/clulab/eidos/tree/master/src/main/scala/org/clulab/wm/eidos/apps) that briefly explain the purpose of each.  Peruse and enjoy!

## Exporter / formats

There are several ways you can export mention information, and each has its own emphasis.  These can be selected for usage in the apps mentioned above through the [`apps.conf`]. 
 (https://github.com/clulab/eidos/blob/master/src/main/resources/org/clulab/wm/eidos/apps/apps.conf), by including them in `apps.exportAs = [...]`.

- [jsonld](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/JSONLDExporter.scala): the go-to export format, which is a proper serialization.  This verbose output contains _all_ the information about the mentions and the document from whence they came.
- [serialized](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/SerializedExporter.scala): produces a binary file with the odin mentions serialized with java serialization.  This (a) doesn't include the `EidosMention`s, which carry a lot of the metadata and (b) is prone to versioning issues as the code changes frequently, so for a serialization that is more reliable you should use `jsonld`.
- [grounding](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/GroundingAnnotationExporter.scala): produces a csv file that can be used for evaluating system groundings.  Note that this is likely only currently compatible with the _flat_ groundings.
- [ground](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/GroundExporter.scala): extends the `jsonld` exporter, but prior to export _grounds_ the mentions to the desired/specified ontology(ies).
- [reground](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/RegroundExporter.scala): same as above (todo: remove/deprecate?), currently also creates a debug log for information about the groundings that were produced.
- [debugGrounding](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/DebugGroundingExporter.scala): produces a text log of the groundings produced by the [SRLCompositionalGrounder](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/groundings/grounders/SRLCompositionalGrounder.scala). Less information provided than the `groundingInsight` exporter
- [groundingInsight](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/GroundingInsightExporter.scala): produces a verbose text log of the groundings produced by the [SRLCompositionalGrounder](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/groundings/grounders/SRLCompositionalGrounder.scala), including the semantic roles for the sentence, etc.  Used for in-depth analysis of what groundings are produced and why.