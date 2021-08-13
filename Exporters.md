# Exporters

One key element of any good information extraction pipeline is the ability to export the found information.  In Eidos, there are several ways to export mentions, depending on your needs.  Some of these are standalone apps, while others are implemented as [`Exporters`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/exporters/Exporter.scala) and used within an app by being specified in `eidos.conf`.  Here are some of the more useful apps/formats.

## Apps

By far my favorite two apps for general purpose needs are [`ExtractAndExport`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/apps/extract/ExtractAndExport.scala) and [`ReconstituteAndExport`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/apps/reconstitute/ReconstituteAndExport.scala).  The former is used when you want to go from text to mentions, the latter when you already have mentions (as [jsonld](https://github.com/clulab/eidos/wiki/JSON-LD)) and need to reprocess and reexport them (in the same or different format).
For each of these, you can specify one or more export formats and they will magically appear.  See format descriptions below.

Other apps are plentiful and useful.  Keith has done a fantastic job adding [readmes](https://github.com/clulab/eidos/tree/master/src/main/scala/org/clulab/wm/eidos/apps) that briefly explain the purpose of each.  Peruse and enjoy!

## Exporter / formats

There are several ways you can export mention information, and each has its own emphasis.  While I won't describe all of these (some are fairly well deprecated), here are the ones that are most likely to be useful and/or to serve as examples for new Exporter formats: